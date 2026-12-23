# SwipeClean

Swipe left to mark a photo for deletion, right to keep it. Nothing is deleted
until you tap **Review**, then **Delete**, and confirm the iOS prompt.

## Install on your iPhone (needs Xcode 16 or later, iOS 17 or later)

1. Install Xcode from the Mac App Store, open it once and let it add the iOS platform.
2. Open `SwipeClean.xcodeproj`.
3. Xcode > Settings > Accounts: add your Apple ID.
4. Select the SwipeClean target > Signing & Capabilities > choose your team.
   If the bundle identifier is taken, change it.
5. Connect the iPhone, turn on Developer Mode (Settings > Privacy & Security),
   choose the phone as the run destination and press Run.

With a free Apple ID the app stops opening after 7 days; run it again to renew.

## Test

- `Cmd+U` in Xcode: logic tests and a swipe UI test (which uses pretend photos).
- `swift test`: logic tests only.

## Check on a real phone before trusting it

Use a few photos you don't care about.

- [ ] Left swipe then Delete: only those photos move to Recently Deleted.
- [ ] Tap "Don't Allow" on the iOS prompt: nothing is deleted, marks remain.
- [ ] Undo, and tap-to-keep in Review, take photos off the list.
- [ ] "Limited access" shows only the chosen photos.
- [ ] Offline with iCloud photos: no crash.

## Not in this version

Videos, albums, and remembering kept photos between launches. Closing the app
clears the marks; it never deletes anything.

With iCloud Photos on, deleting also removes the photo from your other devices.
