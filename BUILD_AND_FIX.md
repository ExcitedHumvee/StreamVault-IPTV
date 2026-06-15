# StreamVault-IPTV: 4K HDR Buffer Fix

This fork increases the live streaming buffer sizes in StreamVault-IPTV to improve playback smoothness for high-bitrate 4K HDR IPTV channels.

---

## The Problem

4K HDR IPTV channels (live HLS and MPEG-TS streams) buffer frequently and playback is not smooth. Other IPTV apps (e.g. TiviMate) play the same channels without issue on the same device and network.

### Root Cause Analysis

After auditing the player module, the buffer sizes for live streams are dramatically undersized for high-bitrate 4K content. The player uses **time-based** buffer thresholds that were designed for HD content (5–15 Mbps) but are insufficient for 4K HDR (25–50+ Mbps).

#### Original Buffer Values (in `PlaybackBufferPolicies.kt`)

| Constant | Original Value | Problem |
|---|---|---|
| `PLAYBACK_BUFFER_MS` | 1,500 ms (1.5s) | ~9 MB at 50 Mbps — exhausted instantly |
| `REBUFFER_MS` | 5,000 ms (5s) | Only ~31 MB after a rebuffer event |
| `LIVE_MIN_BUFFER_MS` (HLS) | 8,000 ms (8s) | No size floor for HLS streams |
| `LIVE_MAX_BUFFER_MS` (HLS) | 30,000 ms (30s) | — |
| `MPEG_TS_LIVE_MIN_BUFFER_MS` | 5,000 ms (5s) | Even worse for MPEG-TS |
| `MPEG_TS_LIVE_MAX_BUFFER_MS` | 10,000 ms (10s) | — |
| `targetBufferBytes` (HLS) | -1 (disabled) | No byte-based buffer floor |
| `targetBufferBytes` (MPEG-TS) | 16 MB | Inadequate for 4K HDR |

With `prioritizeTimeOverSizeThresholds = true`, the player uses **time-based thresholds**. For a 50 Mbps 4K stream:
- 1.5s of playback buffer = ~9 MB of data
- Any momentary network hiccup exhausts this completely
- The player then enters a rebuffer cycle with only 5s of recovery buffer

### Why Other Apps Work Fine

Apps like TiviMate use larger buffer defaults (typically 10–30 seconds of playback buffer, 30–60 seconds minimum). Some also use size-based buffer targets instead of time-based, which scale naturally with bitrate.

---

## The Fix

### File Changed

`player/src/main/java/com/streamvault/player/playback/PlaybackBufferPolicies.kt`

### Changes Made

| Constant | Before | After | Multiplier |
|---|---|---|---|
| `PLAYBACK_BUFFER_MS` | 1,500 ms | **12,000 ms** | 8× |
| `REBUFFER_MS` | 5,000 ms | **15,000 ms** | 3× |
| `LIVE_MIN_BUFFER_MS` (HLS) | 8,000 ms | **30,000 ms** | 3.75× |
| `LIVE_MAX_BUFFER_MS` (HLS) | 30,000 ms | **90,000 ms** | 3× |
| `COMPAT_LIVE_MIN_BUFFER_MS` | 15,000 ms | **45,000 ms** | 3× |
| `COMPAT_LIVE_MAX_BUFFER_MS` | 45,000 ms | **120,000 ms** | 2.67× |
| `MPEG_TS_LIVE_MIN_BUFFER_MS` | 5,000 ms | **15,000 ms** | 3× |
| `MPEG_TS_LIVE_MAX_BUFFER_MS` | 10,000 ms | **30,000 ms** | 3× |
| `MPEG_TS_LIVE_TARGET_BUFFER_BYTES` | 16 MB | **48 MB** | 3× |
| `LIVE_TARGET_BUFFER_BYTES` (HLS, new) | disabled (-1) | **32 MB** | NEW |

#### Why these values?

- `REBUFFER_MS` is capped at the smallest `minBufferMs` value (15,000ms for MPEG-TS) because Media3 enforces `minBufferMs >= bufferForPlaybackAfterRebufferMs`
- Byte targets provide a floor that scales with content bitrate
- Time values were chosen to provide 3–8× more headroom while keeping channel switch time acceptable (< 15 seconds)

#### What was NOT changed

- VOD buffer values remain at their original generous defaults (90s min, 240s max)
- All other player settings (decoder, retry, stall detection) are untouched
- No logic changes — only constant values were modified

### Media3 Constraint

Media3's `DefaultLoadControl.setBufferDurationsMs()` enforces:
```
minBufferMs >= bufferForPlaybackAfterRebufferMs
```
Our `REBUFFER_MS` maps to `bufferForPlaybackAfterRebufferMs`, so it must be ≤ the smallest `minBufferMs` across all policies (which is `MPEG_TS_LIVE_MIN_BUFFER_MS = 15,000`).

---

## Critical: Decoder Mode Must Be AUTO

### The Problem with HARDWARE Mode

Setting Decoder Mode to `HARDWARE` (or HARDWARE_PREFERRED) forces the Android TV's hardware HEVC decoder. On many Android TV devices, the hardware HEVC decoder is **unreliable for high-bitrate 4K HDR streams**, leading to:

1. **Video stall** — the decoder stops producing frames
2. **TsExtractor crash** — on reconnect, the TS extractor fails on a seek operation with `IllegalStateException`
3. **Retry cascade** — the player retries up to 10 times, cycling through "black screen → retrying HLS" for 50+ seconds

This was confirmed via logcat on an Android TV device (Sony/Panasonic with `OMX.MS.HEVC.Decoder`):

```
video-stall  decoder=OMX.MS.HEVC.Decoder  policy=HARDWARE_PREFERRED
    ↓
IllegalStateException at TsExtractor.seek()
    ↓
retry attempt=7 delayMs=5000  (already cycling for ~50s)
```

### The Fix

**Settings → Playback → Decoder Mode → `AUTO`**

`AUTO` mode lets the app's compatibility heuristics choose the best decoder for each stream. It learns from past successes/failures per device, decoder, and stream type. If `AUTO` still has issues, try `SOFTWARE` to bypass the hardware decoder entirely.

> ⚠️ This bug exists in the **original app too** — it's a device/decoder issue, not something introduced by our buffer changes. The larger buffers may actually make it more noticeable because the decoder has more data to chew through before stalling.

---

## How to Build (from scratch on macOS)

### Prerequisites

- **macOS** (Apple Silicon or Intel)
- **~70 GB free disk space** (for Android SDK + build artifacts)
- **Homebrew** (for JDK installation)

### Step 1: Install Java JDK 17

```bash
brew install openjdk@17

# Symlink so macOS finds it (requires your password)
sudo ln -sfn /opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk \
  /Library/Java/JavaVirtualMachines/openjdk-17.jdk

# Verify
java -version   # should show 17.x
```

### Step 2: Install Android Studio + SDK

#### Option A — Full Android Studio (recommended for beginners)
1. Download from https://developer.android.com/studio
2. Drag to /Applications, launch once, go through setup wizard
3. The wizard downloads Android SDK automatically

#### Option B — Command-line only (lightweight)
```bash
# Install Android command-line tools
brew install --cask android-commandlinetools

# Set environment variables (add to ~/.zshrc)
export ANDROID_HOME="$HOME/Library/Android/sdk"
export ANDROID_SDK_ROOT="$HOME/Library/Android/sdk"
export JAVA_HOME="/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home"
export PATH="$ANDROID_HOME/platform-tools:$ANDROID_HOME/tools:/opt/homebrew/opt/openjdk@17/bin:$PATH"

# Create SDK directory and install required components
mkdir -p "$ANDROID_HOME"
sdkmanager --sdk_root="$ANDROID_HOME" \
  "platform-tools" \
  "build-tools;35.0.0" \
  "platforms;android-35" \
  "platforms;android-36"

# Accept licenses (required)
yes | sdkmanager --sdk_root="$ANDROID_HOME" --licenses
```

### Step 3: Clone and Configure

```bash
git clone https://github.com/Davidona/StreamVault-IPTV.git
cd StreamVault-IPTV

# Tell Gradle where the SDK is
echo "sdk.dir=$HOME/Library/Android/sdk" > local.properties
```

### Step 4: Apply the Buffer Fix

Edit `player/src/main/java/com/streamvault/player/playback/PlaybackBufferPolicies.kt`.

The diff is shown above in [The Fix](#the-fix) section, or you can reference the commit in this fork.

### Step 5: Build the Debug APK

```bash
# Make the Gradle wrapper executable (first time)
chmod +x gradlew

# Build the debug APK
./gradlew :app:assembleDebug
```

The APK will be at:
```
app/build/outputs/apk/debug/app-debug.apk
```

### Step 6: (Optional) Run Unit Tests

```bash
./gradlew :player:test
```

---

## How to Install on Android TV

### 1. Enable ADB Debugging on the TV
- Settings → Device Preferences → About
- Tap **Build** 7 times to enable Developer Options
- Settings → Device Preferences → Developer Options
- Enable **USB debugging** (or ADB debugging)

### 2. Get the TV's IP Address
Settings → Network → look for IP (e.g., `192.168.1.x`)

### 3. Connect and Install

```bash
# Connect via ADB
adb connect <TV_IP_ADDRESS>:5555

# Uninstall the Play Store version (different signing key)
adb uninstall com.streamvault.app

# Install the debug APK
adb install app/build/outputs/apk/debug/app-debug.apk
```

**Note:** The debug APK installs as `com.streamvault.app.debug` (separate from the official `com.streamvault.app`). This means:
- Both versions can coexist on the same device
- You can A/B test easily — force-stop one, try the other
- ⚠️ Using both simultaneously with the same IPTV credentials may trigger provider connection limits (HTTP 458 errors)

### 4. Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| App crashes on launch | Missing permissions or data | Clear app data, re-add provider |
| HTTP 458 error | Provider connection limit | Force-stop the other StreamVault app |
| Black screen → retrying HLS loop | Hardware HEVC decoder stall | **Decoder Mode → AUTO** (Settings → Playback) |
| Black screen, no playback | Stream URL changed | Re-sync provider or refresh M3U URL |
| `minBufferMs cannot be less than...` | Buffer constraint violation | Ensure `REBUFFER_MS <= all minBufferMs values` |
| Frequent buffering despite good network | Buffer too small for high-bitrate stream | This fix addresses this; verify changes applied |

---

## Environment Tested

| Component | Version/Details |
|---|---|
| macOS | 26.3 (Apple M2) |
| Java | OpenJDK 17.0.19 (Homebrew) |
| Android SDK | Platform 36, Build Tools 35.0.0 |
| Gradle | Wrapper (project-bundled) |
| StreamVault Base | v1.0.14 (stable release tag) |
| APK Size | ~45 MB (debug) |
| Test Device | Android TV (IP: 192.168.1.11) |

---

## Key Files for Further Tuning

| File | What It Controls |
|---|---|
| `player/.../PlaybackBufferPolicies.kt` | Buffer sizes (this fix) |
| `player/.../PlayerTimeoutProfile.kt` | HTTP connect/read/write timeouts |
| `player/.../PlayerRetryPolicy.kt` | Retry counts and delays |
| `player/.../VideoStallDetector.kt` | Stall detection thresholds |
| `player/.../DecoderPreferencePolicy.kt` | Hardware vs software decoder |
| `player/.../CodecPreference.kt` | Codec selection and bad-decoder blocklist |
| `player/.../PlayerHttpProtocolPolicy.kt` | HTTP/1.1 vs HTTP/2 selection |
| `player/.../PlaybackStallRecoveryPolicy.kt` | Recovery actions on stall |

---

## Known Limitations of This Fix

1. **Buffer values are static** — they don't adapt to detected stream resolution or bitrate. A future improvement would scale buffers based on `VideoFormat` width/height/bitrate.

2. **Larger buffers = slightly slower channel switching** — ~3–8 second additional delay on first load. Acceptable trade-off for smooth 4K.

3. **Memory usage increases** — peak buffer memory goes from ~16 MB to ~48 MB (MPEG-TS) and from unbounded to ~32 MB floor (HLS). Negligible on modern Android TV devices with 2+ GB RAM.

4. **Not tested on all Android TV hardware** — results may vary by device codec support, Android version, and network conditions.

---

## Related GitHub Issues (Upstream)

- [#26](https://github.com/Davidona/StreamVault-IPTV/issues/26) — Resolution switching causes freezing
- [#68](https://github.com/Davidona/StreamVault-IPTV/issues/68) — General buffering during playback
- [#8](https://github.com/Davidona/StreamVault-IPTV/issues/8) — Response Code 509 (bandwidth limit)

---

## License

This fork retains the original StreamVault Source-Available License (Non-Commercial).
