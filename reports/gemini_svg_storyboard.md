Here is a storyboard for four precise, explanatory SVG diagrams designed to fit seamlessly into your technical blog post. The diagrams avoid decorative fluff and strictly adhere to the technical evidence from the APK teardown to illustrate the structural differences between Instagram and the OEM app.

---

### Diagram 1: The Camera Access Divide
**Focus:** Illustrates the high-level tier difference between a system-privileged app and a standard third-party app.
**Title:** Camera Access Tiers: Public vs. Privileged

**Nodes (6):**
1. **Camera Hardware & ISP:** (Base layer)
2. **Android Camera HAL / Vendor Stack:** (Core hardware interface)
3. **Public Android Camera API:** (Camera2/CameraX standard layer)
4. **Third-Party App (Instagram):** (Top layer, left)
5. **Private Vendor Interface:** (OEM ROM layer)
6. **OEM System App (RedMagic Camera):** (Top layer, right, labeled `/system/priv-app`)

**Arrows & Flow:**
- [Camera Hardware] ➔ [Android Camera HAL]
- [Android Camera HAL] ➔ [Public Android Camera API] ➔ [Third-Party App] (Standard solid line)
- [Android Camera HAL] ➔ [Private Vendor Interface] ➔ [OEM System App] (Thicker, highlighted line)

**Caption:** 
Instagram relies on standard public Android camera APIs, while the OEM Camera app operates with system privileges, tapping directly into vendor-specific interfaces and private device ROM features.

---

### Diagram 2: The Public Capture Path
**Focus:** Shows how Instagram correctly requests a public capture (not just an illegal screenshot), but is limited to standard consumer endpoints.
**Title:** Standard Public Capture Path (Instagram)

**Nodes (6):**
1. **Standard Capture Request:** (No vendor session keys)
2. **Camera Framework:** (Handles public requests)
3. **Standard Stream Output:** (Preview / Basic Still Capture)
4. **Buffer Handoff:** (BufferQueue / Gralloc)
5. **App Endpoints:** (SurfaceTexture / ImageReader)
6. **Final Standard Photo:** (Processed with constrained data)

**Arrows & Flow:**
- [Standard Capture Request] ➔ [Camera Framework]
- [Camera Framework] ➔ [Standard Stream Output] ➔ [Buffer Handoff]
- [Buffer Handoff] ➔ [App Endpoints]
- [App Endpoints] ➔ [Final Standard Photo]

**Caption:** 
Third-party apps request and receive standard camera streams. Android maps these public streams into surfaces (like SurfaceTexture or ImageReader) for the app to consume, filter, and save.

---

### Diagram 3: OEM Privileged Capture & Offline Transfer
**Focus:** Highlights the specific evidence: session keys, physical camera routing, and the hidden shared-memory side channel.
**Title:** Privileged OEM Capture & Offline Transfer

**Nodes (7):**
1. **OEM Capture Request:** (Advanced configuration)
2. **Vendor Session Keys:** (Qualcomm / Nubia CHI parameters)
3. **Multi-Frame & Physical Routing:** (Directing exact sensor behavior)
4. **Standard Output:** (YUV / Preview)
5. **Offline SharedMemory Payload:** (Auxiliary / Low-exposure / Bokeh data)
6. **OEM Camera Callback:** (`OfflineJpegPictureCallback`)
7. **Background Data Queue:** (For heavy computation)

**Arrows & Flow:**
- [OEM Capture Request] + [Vendor Session Keys] ➔ [Multi-Frame & Physical Routing]
- [Multi-Frame & Physical Routing] splits into two paths:
  ➔ [Standard Output]
  ➔ [Offline SharedMemory Payload]
- Both ➔ [OEM Camera Callback] ➔ [Background Data Queue]

**Caption:** 
The OEM app passes private session keys to control sensor routing and multi-frame logic. Crucially, it receives extra auxiliary payloads via an offline shared-memory transfer that public apps cannot see.

---

### Diagram 4: Device-Specific Native Processing Stack
**Focus:** Breaks down the native C++ library stack that handles the offline data, showing why Instagram's post-processing cannot match it.
**Title:** RedMagic Native Post-Processing Stack

**Nodes (6):**
1. **Raw & Auxiliary Payloads:** (From the offline transfer)
2. **Hardware Buffer Interop:** (`AHardwareBuffer` / EGL bindings)
3. **GPU Compute Path:** (OpenCL / Fast YUV Conversion)
4. **Neural Network Path:** (QNN / TFlite Models)
5. **Computational Algorithms:** (Raw HDR / MFNR / ArcSoft Beauty)
6. **Final Processed OEM Photo:** (True device-optimized output)

**Arrows & Flow:**
- [Raw & Auxiliary Payloads] ➔ [Hardware Buffer Interop]
- [Hardware Buffer Interop] splits parallel into:
  ➔ [GPU Compute Path]
  ➔ [Neural Network Path]
  ➔ [Computational Algorithms]
- All processing paths converge ➔ [Final Processed OEM Photo]

**Caption:** 
Once the OEM app captures the full array of multi-frame and auxiliary data, it pushes those massive payloads through a custom, hardware-accelerated pipeline utilizing device GPUs, NPUs, and highly tuned proprietary algorithms.