# User Journey Map: Smart Home App
**Scope:** From initial awareness to daily adoption, tracking both the Tech-Forward Optimizer (Aarav) and the Hesitant Traditionalist (Meena).

---

## Phase 1: Discovery & Purchase
*The hook that gets the product into an Indian middle-class home.*

| Metric / Dimension | Aarav (Tech-Forward) | Meena (Elderly Parent) |
| :--- | :--- | :--- |
| **User Action** | Sees a tech reel on Instagram showing automated geyser scheduling and electricity bill savings. Buys a smart hub and 4 smart switches online. | Hears Aarav talking about "smart switches" during dinner. Wonders if it means she won't have to get up to turn off the fan. |
| **Mindset & Thoughts** | *"If this can cut down our summer AC bill by even 15%, it pays for itself in three months."* | *"Our regular switches work perfectly fine. Why waste money on fancy plastics?"* |
| **Friction Points** | Overwhelmed by competing ecosystems (Tuya, SmartLife, Apple Home, native brand apps). Unsure about compatibility with existing modular switchboards. | Fear of the unknown. Worried she will be forced to use a smartphone just to turn on a light. |
| **UX Opportunity** | **Clear Value Calculators:** Show direct ROI (Return on Investment) metrics on the landing page tailored to Indian appliance ratings (e.g., 5-star BEE ratings). | **Reassurance Messaging:** Emphasize that physical switches will still function normally even after the smart upgrade. |

---

## Phase 2: Unboxing & Setup
*The critical first 30 minutes where tech anxiety peaks.*

| Metric / Dimension | Aarav (Tech-Forward) | Meena (Elderly Parent) |
| :--- | :--- | :--- |
| **User Action** | Downloads the app, creates an account, attempts to pair the smart hub via 2.4GHz Wi-Fi network. | Watches Aarav unscrew a board or plug in a hub. Feels completely detached from the process. |
| **Mindset & Thoughts** | *"Why is this taking so long to pair? My router dual-band steering is confusing the app."* | *"This looks complicated. I hope he doesn't mess up the household wiring."* |
| **Friction Points** | App fails to auto-detect devices because location permissions or Bluetooth toggles are off. Cryptic pairing errors with no clear troubleshooting steps. | No role in the setup. Feels like a guest in her own smart home because she doesn't know how the hidden magic works. |
| **UX Opportunity** | **Smart Diagnostics:** Instead of generic "Pairing Failed", provide a visual checklist (e.g., "Is your phone on the 2.4GHz band? Click here to fix"). | **"Shared with Family" Onboarding:** Send a simple, automated WhatsApp invite link to Meena that opens a lightweight, simplified viewer mode with zero configuration needed. |

---

## Phase 3: Daily Use (The Honeymoon Period)
*Establishing a routine when everything functions smoothly.*

| Metric / Dimension | Aarav (Tech-Forward) | Meena (Elderly Parent) |
| :--- | :--- | :--- |
| **User Action** | Sets a routine: "Turn on geyser at 7:00 AM, turn off at 7:30 AM." Uses widgets on his home screen for quick control. | Discovers she can ask Alexa in Hindi (*"Alexa, kitchen ki light chalu karo"*) or uses a simplified dedicated tablet dashboard. |
| **Mindset & Thoughts** | *"This is perfect. I don't have to remind anyone to turn off the heavy appliances anymore."* | *"It feels nice to turn off the AC from my bed without getting up when it gets too cold at 3 AM."* |
| **Friction Points** | Noticeable latency (lag) between tapping the app and the appliance responding if the cloud server is slow. | Forgets the exact voice command phrasing. Sliders on the screen are too sensitive for older fingers, making a 50% fan speed hard to target. |
| **UX Opportunity** | **Local Network Control:** Prioritize local Wi-Fi commands over cloud pinging to reduce latency to under 100ms. | **High-Contrast, Tap-Target UI:** Design large, predictable buttons with text labels (*On/Off*) instead of subtle color-changing abstract icons. |

---

## Phase 4: Frustration & System Breakdown
*The inevitability of real-world infrastructure failures.*

| Metric / Dimension | Aarav (Tech-Forward) | Meena (Elderly Parent) |
| :--- | :--- | :--- |
| **User Action** | Receives complaints from home while at the office. The internet router crashed due to a local power fluctuation, causing all automations to break. | The maid uses the physical main wall switch to turn off a lamp. The app now says "Device Offline". Meena taps the app frantically, but nothing happens. |
| **Mindset & Thoughts** | *"The whole system is fragile. One router reboot shouldn't paralyze my entire house."* | *"I knew it. This digital stuff is completely unreliable. I am locked out of my own room."* |
| **Friction Points** | No remote fallback. App lacks a clear "offline status map" to show *why* things are dead. | Complete loss of autonomy. The app shows loading spinners indefinitely without explaining what physical action she can take to override it. |
| **UX Opportunity** | **Offline Mesh Warning:** Detect if the hub is down and display a persistent, non-technical banner: *"Your internet is resting. Use physical switches for now."* | **The Physical Override Safe-State:** Software alerts that remind users: *"If the app won't connect, flipping the physical wall switch twice resets it to a normal light."* |

---

## Phase 5: Churn vs. Habituation
*The fork in the road: Do they keep using it, or abandon it?*

| Metric / Dimension | Aarav (Tech-Forward) | Meena (Elderly Parent) |
| :--- | :--- | :--- |
| **User Action** | Reverts complex automations back to manual controls because keeping up with family complaints isn't worth the effort. | Stops opening the app entirely. Goes back to relying purely on physical switches, ignoring the smart features. |
| **Mindset & Thoughts** | *"It's a cool gimmick for a bachelor pad, but too high-maintenance for a family home."* | *"It’s better if I just do things the old way. At least I know it works."* |
| **Friction Points** | **Passive Abandonment:** The devices stay plugged in, but the "smart" layer is dead. The app is buried in a folder or uninstalled. | Total loss of confidence in smart technology. |
| **UX Opportunity** | **Weekly Utility Digests:** Show a summary of real value delivered (e.g., *"This week, your automations saved 22 units of electricity (~₹180)"*) to reinforce retention. | **Voice Feedback Loops:** If a voice command fails twice, the hub speaks a helpful hint instead of staying silent. |
