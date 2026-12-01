parentTopic:: [[Computer graphics]]

# Present modes comparison

| Mode                |   Tearing    |    Block when full    |      Drops frames       | Latency    | FPS on 60 Hz monitor       | Pacing                        | Images (VRAM)      | Guaranteed |
| ------------------- |:------------:|:---------------------:|:-----------------------:| ---------- | -------------------------- | ----------------------------- | ------------------ |:----------:|
| `IMMEDIATE`         |      ✅      |     ❌ (no queue)     |            —            | 🟢 lowest  | 🟢 uncapped, all visible   | 🔴 uneven + torn              | 🟢 2               |     ❌     |
| `MAILBOX`           |      ❌      | ❌ (replaces pending) | ✅ (on present, 1-slot) | 🟢 low     | 🟢 uncapped → 60 shown     | 🔴 uneven (judder)            | 🔴 3+ required     |     ❌     |
| `FIFO`              |      ❌      |          ✅           |           ❌            | 🔴 highest | 🔴 60; 30 on a miss        | 🟢 exact 16.67 ms             | 🟢 2               |     ✅     |
| `FIFO_RELAXED`      | ✅ (if late) |          ✅           |           ❌            | 🔴 high    | 🟡 60; stays ~60 on a miss | 🟡 even except misses         | 🟢 2               |     ❌     |
| `FIFO_LATEST_READY` |      ❌      |          ✅           | ✅ (on vblank, N-slots) | 🟡 medium  | 🟢 uncapped → 60 shown     | 🟡 vblank-locked, varying age | 🟡 3+ to run ahead |     ❌     |

  **Pacing** = consistency of the time step between displayed frames. FIFO is the only mode that guarantees a uniform step; the uncapped modes display fresh frames whose render times are irregular, so motion judders even without tearing. Fix with your own frame pacing via
  `VK_GOOGLE_display_timing` / `VK_KHR_present_wait`.

  ### 1. MAILBOX vs FIFO_LATEST_READY

  Both show the newest frame without tearing; they differ in *when* they discard.

  - **MAILBOX** discards at present time: a new present kicks the pending image out of the 1-slot mailbox, even if the newcomer hasn't finished rendering. If it isn't done by vblank, the already-finished frame you threw away is lost and the display repeats an older one.
  - **FIFO_LATEST_READY** discards at vblank, choosing the latest image whose rendering has actually completed. Never trades a finished frame for an unfinished one.
  - MAILBOX never blocks (needs ≥3 images for that); LATEST_READY still blocks when all images are in flight, with a queue deeper than one slot.

  ### 2. FIFO vs FIFO_RELAXED

  Identical while you hit vsync. They differ only when a frame arrives *after* its vblank has passed:

  - **FIFO** makes it wait for the next vblank — one late frame halves effective framerate (60 → 30) and causes a visible hitch.
  - **FIFO_RELAXED** presents it immediately, tearing once, then resyncs. Smoother under occasional misses; pick it if intermittent tearing beats stutter.

  ### 3. FIFO vs FIFO_LATEST_READY

  Both tear-free and vblank-paced; the question is what happens when you render faster than the display.

  - **FIFO** applies backpressure: the app blocks in `vkAcquireNextImageKHR`, runs at exactly 60 FPS, every frame is displayed, and latency grows with queue depth (deeper swapchain = more lag).
  - **FIFO_LATEST_READY** lets the app run ahead past 60; surplus frames are dropped at vblank so the displayed frame is the freshest one. Lower, more stable input latency at the cost of wasted GPU work and power.
  - FIFO is the only universally supported mode and the safe default; LATEST_READY requires `VK_KHR_present_mode_fifo_latest_ready` (promoted from the EXT version).

  ### 4. Which mode should I pick (assuming all are supported)?

  ```mermaid
  flowchart TD
      A([Pick a present mode]) --> B{Is tearing<br/>acceptable?}
      B -- "yes — want absolute<br/>minimum latency" --> C[IMMEDIATE]
      B -- no --> D{Can you render<br/>faster than refresh?}

      D -- "no, you often<br/>miss vblank" --> E{Prefer one torn frame<br/>over a 60→30 hitch?}
      E -- yes --> F[FIFO_RELAXED]
      E -- no --> G[FIFO]

      D -- yes --> H{What matters most?}
      H -- "smooth pacing,<br/>battery, VRAM" --> G
      H -- "input latency,<br/>freshest frame" --> I{Must the app<br/>never block?}
      I -- "no — prefer not<br/>wasting finished frames" --> J[FIFO_LATEST_READY]
      I -- yes --> K[MAILBOX]
  ```

  **Cheat sheet**

  - **FIFO** — the default. Pick it unless you have a specific reason not to: even pacing, lowest power, 2 images, universally supported. Right for UI, video playback, mobile, anything battery-powered.
  - **FIFO_RELAXED** — FIFO for apps that sometimes miss vblank. Trades a rare tear for not halving the framerate.
  - **FIFO_LATEST_READY** — the modern low-latency choice when you have GPU headroom. Strictly better frame selection than MAILBOX; prefer it whenever it's available.
  - **MAILBOX** — same niche, but guarantees the app never blocks on acquire. Use when you want a fully decoupled render loop and can afford 3+ images.
  - **IMMEDIATE** — benchmarking, or competitive input-latency scenarios where tearing is genuinely acceptable.

  ---

  # Present modes implementation
  ## DXVK
  ## RADV

# API Calls

One row per distinct *usage*. Where a single entry point has several unrelated jobs — `vkGetPhysicalDeviceSurfaceCapabilities2KHR` reports image counts *and* present-mode compatibility *and* present-timing capabilities — each job gets its own row. A `↳` row is a `pNext` struct or flag riding on the call above it.

## 1. Physical device queries (surface-specific)

| Call                                                  | What is queries                                                               | Notes                                                                 |
| ----------------------------------------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `vkGetPhysicalDeviceSurfaceSupportKHR`                | Whether a queue family can present to this surface                            |                                                                       |
| `vkGetPhysicalDeviceSurfaceFormats[2]KHR`             | Supported format + colorspace pairs                                           |                                                                       |
| `vkGetPhysicalDeviceSurfacePresentModes{KHR/2EXT}`    | Supported present modes                                                       | The v2 form allows `pNext` chains.                                    |
| `vkGetPhysicalDeviceSurfacePresentModes2EXT`          | Same, scoped to a full-screen-exclusive configuration                         |                                                                       |
| `vkGetPhysicalDeviceSurfaceCapabilities[2]KHR`        | Base capabilities (e.g. image counts, extents) for a surface                  | The v2 form allows `pNext` chains below.                              |
| ↳ `VkSurfacePresentModeKHR` (in)                      | Allows passing present mode and scope some of the returned capabilities to it |                                                                       |
| ↳ `VkSurfacePresentModeCompatibilityKHR` (out)        | Which present modes can be switched to with `VkSwapchainPresentModeInfoKHR`   |                                                                       |
| ↳ `VkSurfaceCapabilitiesPresent{Id,Wait}[2]KHR` (out) | Support for present tagging and waiting                                       | The v2 extensions made this a per-surface query, v1 was device level. |
| ↳ `VkPresentTimingSurfaceCapabilitiesEXT` (out)       | Support for present timing and setting target time.                           |                                                                       |


## 2. Swapchain creation

| Call                                                                                                              | Role                                                       | Notes                                                        |
| ----------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------ |
| `vkCreateWin32SurfaceKHR`</br>`vkCreateXcbSurfaceKHR`</br>`vkCreateXcbSurfaceKHR`</br>`vkCreateWaylandSurfaceKHR` | Create surface                                             |                                                              |
| `vkCreateSwapchainKHR`                                                                                            | Create swapchain                                           |                                                              |
| ↳ `VkSwapchainPresentModesCreateInfoKHR`                                                                          | Opt-in to present mode switching, specify switchable modes | Must be queried from `VkSurfacePresentModeCompatibilityKHR`. |
| `vkGetSwapchainImagesKHR`                                                                                         | Retrieve swapchain's internal `VkImage` objects            |                                                              |

## 3. Runtime

| Call                                   | Role                                                        | Notes                                                                                  |
| -------------------------------------- | ----------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `vkAcquireNextImage[2]KHR`             | Acquire an image index, signalling a semaphore and/or fence | The v2 form adds a device mask for device groups.                                      |
| `vkQueuePresentKHR`                    | Present                                                     |                                                                                        |
| ↳ `VkPresentId[2]KHR` (in)             | Tag the present with a custom id                            |                                                                                        |
| ↳ `VkSwapchainPresentModeInfoKHR` (in) | Switch present mode                                         | Must be within `VkSwapchainPresentModesCreateInfoKHR` specified on swapchain creation. |
| ↳ `VkPresentTimingsInfoEXT` (in)       | Specify target present time and timing queries              |                                                                                        |
| `vkWaitForPresent[2]KHR`               | Block until a given present id has been presented           |                                                                                        |
| `vkReleaseSwapchainImagesKHR`          | Hand acquired images back without presenting them           | For aborting a frame, or dropping images after a mode or extent change.                |

## 4. Runtime (VK_EXT_present_timing)

| Call                                            | Role                                                   | Notes                                                 |
| ----------------------------------------------- | ------------------------------------------------------ | ----------------------------------------------------- |
| `vkQueuePresentKHR` + `VkPresentTimingsInfoEXT` | Specify target present time and timing queries         |                                                       |
| `vkSetSwapchainPresentTimingQueueSizeEXT`       | Resize the swapchain's internal results queue          | Must be called before presenting with timing queries. |
| `vkGetSwapchainTimingPropertiesEXT`             | Query `refreshDuration` and `refreshInterval`          | Returns current `timingPropertiesCounter`.            |
| `vkGetSwapchainTimeDomainPropertiesEXT`         | Query time domains  and their ids                      | Returns current `timeDomainsCounter`.                 |
| `vkGetPastPresentationTimingEXT`                | Query timing results, pop complete ones from the queue |                                                       |
