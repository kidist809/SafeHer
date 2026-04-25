
Project: SafeHer+

Description: A web-based women’s safety system focused on emergency alerts, live location sharing, and community notifications via email.

Frontend: React (functional components), React Router, CSS (responsive design).
Backend: Firebase Firestore OR Node.js + Express API, Email service (Nodemailer or Firebase Email extension).

Features:
1.  **Home Page (Safety Control Center)**:
    *   Large Emergency SOS button.
    *   On SOS trigger: Get live GPS location, generate Google Maps link, send email alerts to trusted contacts and nearby registered women users.
    *   Email content: User location, Maps link, time, optional message.
    *   Voice Emergency: Detect keyword "help" to trigger SOS.
2.  **Live Location Page**:
    *   Display user location on a map.
    *   Show real-time coordinates during emergency.
    *   Provide shareable Google Maps link.
3.  **Community Alert System (New Page)**:
    *   On SOS trigger: Send notification emails to nearby women users.
    *   Show popup notification: "A nearby user may need help" with approximate location and time.
    *   Users can acknowledge alerts.
4.  **Venting Page (Safe Thoughts)**:
    *   Anonymous posting system for users to write and view posts.
    *   Posts stored in the backend database.
5.  **Fake Call Feature**:
    *   Simulated incoming call screen.
    *   User can set caller name.
6.  **Audio Recording System**:
    *   Record audio when emergency is triggered.
    *   Store recording locally or in the backend.
    *   Attach recording to emergency report.
7.  **Trusted Contact System**:
    *   Add/remove trusted contacts.
    *   Store contacts in backend or localStorage.
    *   Trusted contacts receive emergency emails automatically.

UI Requirements:
*   Clean responsive web design.
*   Soft pink/purple safety theme.
*   Simple navigation (Home, Venting, Community Alerts).
*   Large visible SOS button.

Important Notes:
*   Email-based alerts ONLY (no SMS).
*   Police integration and attacker detection are simulated.
*   Focus on a working prototype for a hackathon demo.
*   Keep code simple, readable, and well-commented.
