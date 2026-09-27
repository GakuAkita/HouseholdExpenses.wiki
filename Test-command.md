## Test RepeatAdd can works properly.

Steps
1. Run start_emulator.bat.
2. Run the debug app on the Android emulator, sign in, and add a monthly RepeatAdd. Sign up or sign in while the emulators are running: the Functions emulator's onUserCreate creates the user's settings, and the job needs them.
3. From functions/, run one of these:
npm run emulator:repeatAdd -- <userId>   # one user (recommended)
npm run emulator:repeatAdd               # every user, like the real job
4. Check the result in the Emulator UI (http://127.0.0.1:5001) under users/<userId>/expenses, or in the app. Look for generatedType: repeat_add___<id>.