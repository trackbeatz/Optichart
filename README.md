# OptichartOptiCheck – Optical Eye Test Charts

OptiCheck is a sleek, mobile-first, single-file web application designed for preliminary visual acuity screening and near-vision reading checks. Built with pure HTML5, vanilla JavaScript, and Tailwind CSS, OptiCheck brings standard clinical optotypes—including Snellen, Tumbling E, Landolt C, and Jaeger reading charts—directly into your browser with real-world physical screen calibration and local history tracking.


✨ Key Features


5-Second Branded Splash Screen: Features a smooth progress bar, subtle pulsing SVG logo, rotating initialization messages, and a manual Skip Intro option.
Physical Screen Calibration (Credit Card Method): Uses a standard credit/debit card width (85.6 mm) slider so the application can calculate your screen’s exact pixel density (px/mm) and render optotypes at accurate physical dimensions.
Multiple Far Distance Acuity Tests:
Snellen Chart: Standard randomized letter rows ranging from 20/200 (6/60) down to 20/15 (6/4.5) with an instant Randomize Rows button to prevent memorization.
Tumbling E: An interactive directional test using SVG optotypes rotated in four directions (up, down, left, right). Tracks score accuracy and automatically advances to smaller lines on correct answers.
Landolt C: An interactive broken-ring gap detection test using crisp vector graphics for language-independent vision screening.
Dual Viewing Distance Toggle: Switch seamlessly between 3 meters (10 ft) and 6 meters (20 ft) for far vision testing; optotype heights automatically rescale in real time.
Full Jaeger Near Vision Reading Chart: Displays unique clinical reading passages from J1 (20/20) through J12 (20/200) on a single high-contrast white card so users can easily assess near vision at 35–40 cm (14–16 in).
Per-Eye Tracking (OU, OD, OS): Record and compare results independently for Both Eyes (OU), Right Eye (OD), and Left Eye (OS).

Persistent Local Storage: Automatically saves your screen calibration ratio (px/mm), dark/light theme preference, and timestamped test history in localStorage.
Dark Mode & Mobile App Shell: Locks the header and bottom navigation bar to mimic a native mobile experience, complete with smooth scrolling content and crisp high-contrast white optotype canvases.
🔬 How Physical Calibration Works
Standard visual acuity charts rely on the principle that a 20/20 (6/6) optotype subtends a total visual angle of 5 arcminutes (\approx 0.0833^\circ) at the eye. At a standard viewing distance of 6 meters (6000 mm), the exact physical height of a 20/20 letter is calculated as:
H_{20/20} = 2 \times 6000 \times \tan\left(\frac{5}{2 \times 60}\right)^\circ \approx 8.7266\text{ mm}
OptiCheck scales every optotype linearly based on your selected viewing distance (D in meters), the Snellen denominator (S), and your calibrated pixel-per-millimeter ratio (P):
\text{Height}_{\text{px}} = \left(8.7266 \times \frac{D}{6} \times \frac{S}{20}\right) \times P
(Note: For mobile screen usability, rendered heights are safely clamped between 8 px and 130 px while preserving relative scaling across rows.)


🚀 Getting Started


Because OptiCheck is packaged as a completely self-contained single-file web application (optichart.html), no build tools, package managers, or backend servers are required.
Download or Clone: Save optichart.html to your device.
Open in a Browser: Double-click optichart.html or open it in any modern mobile or desktop browser (Chrome, Safari, Edge, Firefox).
Internet Connection (Optional for Styling): Tailwind CSS and the Inter Google Font are loaded via CDN. Once cached, the core HTML/JS functionality runs entirely client-side.

📖 Usage Guide


Calibrate Your Screen First
Navigate to the Calibrate tab in the bottom navigation bar.
Hold a standard credit, debit, or ID card (85.6 mm wide) flat against the blue calibration box on your screen.
Drag the slider until the box matches the exact physical width of your card, then tap Save Calibration Settings.
Run a Far Distance Test
Go to the Far Test tab.
Select the eye you are testing (Both Eyes, Right (OD), or Left (OS)), your chart type (Snellen, Tumbling E, or Landolt C), and your viewing distance (3m or 6m).
Stand back to the selected distance in a well-lit room without screen glare.
Select the lowest line you can read clearly in the dropdown and tap Save.
Run a Near Reading Test
Go to the Reading tab and hold your device 35–40 cm (14–16 in) from your eyes.
Tap the smallest paragraph you can read comfortably (J1 to J12) and tap Save Reading.
Review History
Your latest recorded acuity for OD, OS, and OU appears automatically on the Home dashboard.
View the full chronological log or clear all saved records from the Calibrate tab.

🛠️ Tech Stack & Architecture


Structure: Semantic HTML5 with viewport lock for mobile web-app feel.
Styling: Tailwind CSS via CDN with custom darkMode: 'class' configuration and minimal custom CSS for slider thumbs, scrollbar hiding, and keyframe animations.
Logic: Vanilla ES6+ JavaScript managing application state (STATE), dynamic DOM rendering, inline SVG optotype generation, and localStorage persistence.


⚠️ Medical Disclaimer


OptiCheck is designed strictly for educational, informational, and preliminary self-screening purposes. It is not a certified medical device and does not diagnose, treat, cure, or prevent any ocular condition. Screen brightness, ambient lighting, viewing distance inaccuracies, and device resolution can all affect results. Always consult a licensed optometrist or ophthalmologist for a comprehensive eye examination and an official prescription.


📄 License


This project is open source and available for personal, educational, and non-commercial use.
