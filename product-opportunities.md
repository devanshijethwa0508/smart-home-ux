# Product Opportunities & Strategic Recommendations
**Project Focus:** Strategic feature backlog to solve localized smart home friction for urban Indian households.

---

## 1. The Core Paradox of Indian Smart Homes
Most global smart home apps are built on two assumptions: uninterrupted 24/7 high-speed internet and nuclear, tech-homogenous users. In reality, the target segment faces:
* **The Intermittent Infrastructure:** Regular micro-cuts in power and broadband (especially during monsoons).
* **The Diverse Household Ecosystem:** Domestics helpers (maids, cooks) and elderly relatives who need operational access but shouldn't manage system configurations.

Below is the strategic feature roadmap designed to address these gaps.

---

## 2. High-Priority Feature Matrix

| Feature Name | Target Problem | Solution Description | Impact / Effort |
| :--- | :--- | :--- | :--- |
| **Local-First Failback (Offline Mesh)** | App becomes completely useless when the cloud server or home internet drops out. | The app bypasses external cloud servers when the phone is on the same local network. It communicates directly with the smart hub using an offline local mesh protocol so switches still react instantly. | **High Impact** / Medium Effort |
| **"Ghar Ka Sadasya" (Household Profiles)** | Elderly parents get confused by nested menus; granting temporary access to domestic help is too complex. | A 1-click sharing tier via WhatsApp. Generates a restricted, ultra-simplified dashboard interface for parents (large tap zones) and temporary token-based access for delivery agents or cooks. | **High Impact** / Low Effort |
| **BEE Star & Slab Tariff Optimizer** | Users want to save money but find abstract kilowatt-hour (kWh) data hard to map to actual electricity bills. | Integrates localized electricity board tariff structures (e.g., progressive slab rates). The app alerts the user: *"You are approaching Slab 3 pricing; turn off secondary ACs to save ₹400 this week."* | **Medium Impact** / High Effort |
| **Intelligent State Synchronization** | Turning off a physical wall switch kills power to smart bulbs, showing them as permanently "Offline" in the app. | The hub detects when a circuit loses power abruptly rather than via a soft command, sending a proactive alert to the primary user: *"Switchboard 3 has been turned off physically. Toggle it back on to restore automation."* | **High Impact** / Medium Effort |

---

## 3. UI/UX Design Directives for the Accessibility Layer

### For the "Elderly Mode" Toggle
> **Principle:** Zero abstract iconography without explicit text pairing. 

* **Visual Targets:** Minimum touch target size of 48x48dp expanded to **64x64dp** for primary appliance toggles.
* **Haptic Confirmation:** Force a crisp haptic vibration motor pulse on successful toggle events to replicate the tactile "click" of a traditional modular switch.
* **Natural Voice Fallback:** Multi-lingual voice processing (supporting mixed Hinglish inputs like *"Hall ka fan teen par karo"*) directly accessible from a persistent floating widget on the phone's home screen.

---

## 4. Technical Resilience Requirements
1. **State Persistence:** Smart modules must store their execution schedules locally in non-volatile storage (EEPROM). If a power cut occurs at 6:55 AM, the 7:00 AM geyser routine must still trigger perfectly when power returns, even if internet connection hasn't re-established.
2. **Graceful Degradation UX:** Instead of a generic loading spinner or crash screen during internet drops, the app interface should shift to a clean, amber-tinted "Local Mode Only" layout that clearly indicates which devices can still be controlled inside the house.
