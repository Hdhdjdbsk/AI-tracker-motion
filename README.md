# AI Motion — Android-installable PWA

This is a Progressive Web App designed for Android Chrome. It uses the front camera and MediaPipe Pose Landmarker in the browser for experimental pose tracking, basic repetition estimates, simple movement cues, timers, and local workout history.

## Install on your Samsung phone

1. Upload the contents of this folder to a GitHub repository (the files should be at the repository root).
2. In GitHub, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
3. Wait for GitHub Pages to publish the site. Open the published HTTPS URL in Chrome on your phone.
4. Allow camera permission. In Chrome's menu choose **Install app** (or **Add to Home screen** if Install app is not offered). The AI Motion icon will appear on the home screen.

## Important

- First use requires internet access to download the MediaPipe runtime and pose model. The app shell and saved workout history are cached/stored locally; camera pose tracking is not guaranteed to work offline.
- Camera access requires HTTPS or localhost. GitHub Pages supplies HTTPS.
- Pose estimation is a prototype, not a validated trainer. Rep detection and cues are heuristic and may miscount, especially for burpees, bicycle crunches, mountain climbers, and exercises where the body is partly hidden. The app cannot reliably judge every safety-critical technique issue.
- Use the side view for push-ups, planks, bridges, crunches, sit-ups and wall sits; use a front view for jumping jacks and high knees. Keep the relevant joints visible and the phone stable.
- Workout history is stored in this browser's local storage. Clearing browser site data removes it.


V4 stability fix: skeleton connections are defined locally rather than relying on a non-existent PoseLandmarker.POSE_CONNECTIONS property in the Tasks Vision API. This prevents drawing from throwing during every inference frame. Cache name bumped to ai-motion-v4.


Version 5 update: added exercise-specific looping animated visual guides, phase captions, replay and pause/resume controls. The camera tracking and workout history code are preserved from V4.


## V8 demonstration animation fix
- Corrected the CSS selectors: the exercise class is applied directly to the coach visual container, so animation rules now target its SVG character descendants correctly.
- Added visible joint movement for push-ups, squats, lunges, jumping jacks, mountain climbers, high knees and other exercise demos.
- Pause, resume and replay remain available.
- Pose tracking and workout history code are unchanged from the V7 package.


## V9 animation rebuild
- Replaced the previous single-pose rotating figure with a fictional anime fitness trainer built from separate standing and floor poses.
- Added independent joint movement for push-ups, squats, lunges, jumping jacks, high knees, mountain climbers, crunches, bridges and related exercises.
- Preserved the camera pose tracker, workout history and existing workout flows.
- Bumped the service-worker cache to `ai-motion-v9`.


## V10 animation correction
- Rebuilt push-up, knee push-up, and diamond push-up arm artwork with separate upper-arm and forearm segments.
- Added coordinated elbow flexion, torso/head descent, and aligned leg movement for a clearer full-body push-up cycle.
- Preserved the existing pose tracker, workout history, and app features.


## V11 — Miku Nakano-inspired anime trainer
- Reworked the demonstration character with a dark-blue bob hairstyle, blue eyes, headphone details, and a blue athletic outfit palette inspired by Miku Nakano.
- Kept the existing articulated exercise poses and V10 push-up movement logic.
- Updated the service-worker cache name to `ai-motion-v11-miku`.
- This is a hand-drawn, stylized 2D SVG interpretation, not a 3D rig or frame-by-frame animation.
