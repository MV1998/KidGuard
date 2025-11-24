# KidGuard – Parent-Child Device Management App

KidGuard lets parents manage screen time, block apps, track location, lock devices, and disable the camera. Using device admin privileges, it ensures child safety, provides usage insights, and allows remote control—all without requiring enterprise setup.
---

## 🌟 Features Roadmap

Below is a structured **to-do list** of features we plan to implement in the app.

### **Parent App Features**

#### 1️⃣ App Management
- [ ] Block or allow specific apps on the child device
- [ ] Set app usage limits per app

#### 2️⃣ Screen Time Control
- [ ] Lock child device remotely during study or sleep hours
- [ ] Set daily screen time limits

#### 3️⃣ Location Tracking
- [ ] Real-time location updates
- [ ] Geofencing alerts for entering/exiting zones

#### 4️⃣ Device Security & Monitoring
- [ ] Lock device remotely
- [ ] Wipe device data remotely (theft protection)
- [ ] Monitor device status (battery, storage, active apps)

#### 5️⃣ Notifications & Alerts
- [ ] Alert when child tries to access blocked apps
- [ ] Notifications on device activities (e.g., app installs)

#### 6️⃣ Remote Operations via Device Policy Manager
- [ ] Force device lock/unlock
- [ ] Disable camera or other sensors
- [ ] Restrict installation from unknown sources

#### 7️⃣ Usage Reports
- [ ] Weekly or monthly usage reports
- [ ] Insights on app usage, screen time, and location history

---

### **Child App Features**
- [ ] Receive commands from parent app via secure channel
- [ ] Report app usage and device status
- [ ] Enable/disable apps based on parent’s rules
- [ ] Track location for parent monitoring
- [ ] Sync data securely to parent app

---

### 📌 Tech Stack / Notes
- **Android Device Policy Manager** for device management
- **Firebase / Cloud Messaging** for real-time updates & notifications
- **Secure data storage** for usage reports
- **Kotlin / Java** as main programming languages

---

### 🛠 To-Do / Development Plan
1. Setup project & GitHub repo
2. Implement parent-child device connection
3. Integrate Device Policy Manager for remote control
4. Build UI for parent dashboard
5. Build child device listener app
6. Implement notifications & alerts
7. Implement location tracking
8. Implement usage reporting
9. Testing & QA
10. Publish Beta & gather feedback
