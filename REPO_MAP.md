# Repository Map

## Do Not Touch / Skip by Default
- `buildscripts/` — Native dependency builds; only edit for native toolchain changes.
- `app/src/main/jni/` — C++ and JNI bridge internals; skip for app-only work.
- `app/src/main/res/values-*/` — Localized strings and arrays; avoid incidental translation edits.
- `**/build/`, `.gradle/`, `**/generated/`, `**/intermediates/` — Generated outputs; never hand-edit.
- `app/src/main/assets/cacert.pem` — Bundled certificate data; not application logic.
- `fastlane/metadata/` — Store listing text and media; edit only for release metadata.

## Entry/Nav
- `app/src/main/java/is/xyz/mpv/MainActivity.kt` — Hosts startup screen and routes app navigation.
- `app/src/main/java/is/xyz/mpv/MainScreenFragment.kt` — Presents home actions and primary destinations.
- `app/src/main/java/is/xyz/mpv/MPVActivity.kt` — Owns playback activity lifecycle and navigation.
- `app/src/main/AndroidManifest.xml` — Declares app entry points, activities, and services.
- `app/src/debug/AndroidManifest.xml` — Declares debug-only activities and app components.
- `app/src/default/AndroidManifest.xml` — Defines default product-flavor manifest settings.
- `app/src/allstorage/AndroidManifest.xml` — Defines all-storage product-flavor manifest settings.
- `app/src/main/res/layout/activity_main.xml` — Defines main activity screen container.
- `app/src/main/res/layout/fragment_main_screen.xml` — Defines home screen navigation actions.

## Pickers & Lists
- `app/src/main/java/is/xyz/mpv/FilePickerActivity.kt` — Hosts file selection and picker navigation.
- `app/src/main/java/is/xyz/mpv/MPVFilePickerFragment.java` — Connects filesystem picker selections to playback.
- `app/src/main/java/is/xyz/mpv/MPVDocumentPickerFragment.java` — Connects document selections to playback.
- `app/src/main/java/is/xyz/filepicker/AbstractFilePickerFragment.java` — Shares picker navigation and selection behavior.
- `app/src/main/java/is/xyz/filepicker/FilePickerFragment.java` — Browses filesystem entries and handles selection.
- `app/src/main/java/is/xyz/filepicker/DocumentPickerFragment.java` — Browses document-provider files and selection.
- `app/src/main/java/is/xyz/filepicker/FileItemAdapter.java` — Binds file entries into picker rows.
- `app/src/main/java/is/xyz/filepicker/LogicHandler.java` — Implements directory traversal and picker logic.
- `app/src/main/java/is/xyz/filepicker/PlaybackProgress.java` — Associates saved playback progress with files.
- `app/src/main/java/is/xyz/filepicker/ThumbnailCache.java` — Caches thumbnails displayed in file lists.
- `app/src/main/java/is/xyz/filepicker/DividerItemDecoration.java` — Adds separators between picker list entries.
- `app/src/main/res/layout/activity_filepicker.xml` — Defines the file picker activity layout.
- `app/src/main/res/layout/fragment_filepicker_choice.xml` — Defines picker source-choice interface.
- `app/src/main/res/layout/nnf_fragment_filepicker.xml` — Defines shared file picker fragment layout.
- `app/src/main/res/layout/nnf_filepicker_listitem_dir.xml` — Defines directory rows in picker lists.
- `app/src/main/res/layout/nnf_filepicker_listitem_checkable.xml` — Defines selectable file list rows.
- `app/src/main/res/menu/menu_filepicker.xml` — Defines file picker menu actions.

## Playback/Overlays
- `app/src/main/java/is/xyz/mpv/BaseMPVView.kt` — Coordinates player view behavior and playback controls.
- `app/src/main/java/is/xyz/mpv/MPVView.kt` — Implements the embedded playback view.
- `app/src/main/java/is/xyz/mpv/BackgroundPlaybackService.kt` — Maintains playback beyond the activity.
- `app/src/main/java/is/xyz/mpv/NotificationButtonReceiver.kt` — Handles playback actions from notifications.
- `app/src/main/java/is/xyz/mpv/TouchGestures.kt` — Maps touch gestures to player controls.
- `app/src/main/java/is/xyz/mpv/KeyMapping.kt` — Maps keyboard keys to playback actions.
- `app/src/main/java/is/xyz/mpv/PlaylistDialog.kt` — Displays and manages the current playback playlist.
- `app/src/main/java/is/xyz/mpv/PickerDialog.kt` — Provides a reusable playback option picker dialog.
- `app/src/main/java/is/xyz/mpv/DecimalPickerDialog.kt` — Selects decimal values for playback settings.
- `app/src/main/java/is/xyz/mpv/SliderPickerDialog.kt` — Selects playback values through a slider.
- `app/src/main/java/is/xyz/mpv/SpeedPickerDialog.kt` — Selects a playback speed option.
- `app/src/main/java/is/xyz/mpv/SubDelayDialog.kt` — Adjusts subtitle timing during playback.
- `app/src/main/java/is/xyz/mpv/SubTrackDialog.kt` — Selects active subtitle or audio tracks.
- `app/src/main/res/layout/player.xml` — Defines player surface and playback overlay controls.
- `app/src/main/res/layout/dialog_advanced_menu.xml` — Defines advanced playback options overlay.
- `app/src/main/res/layout/dialog_top_menu.xml` — Defines the player top-level menu overlay.
- `app/src/main/res/layout/dialog_playlist.xml` — Defines the playlist overlay dialog.
- `app/src/main/res/layout/dialog_playlist_item.xml` — Defines individual playlist entry rows.
- `app/src/main/res/layout/dialog_track.xml` — Defines audio and subtitle selection dialog.
- `app/src/main/res/layout/dialog_track_item.xml` — Defines individual track selection rows.
- `app/src/main/res/layout/dialog_decimal.xml` — Defines decimal value picker dialog.
- `app/src/main/res/layout/dialog_slider.xml` — Defines slider value picker dialog.

## Preferences & XML
- `app/src/main/java/is/xyz/mpv/preferences/PreferenceActivity.kt` — Hosts application preferences and settings navigation.
- `app/src/main/java/is/xyz/mpv/preferences/AboutActivity.kt` — Displays app information and version details.
- `app/src/main/java/is/xyz/mpv/preferences/ConfigEditDialogPreference.kt` — Edits custom mpv configuration values.
- `app/src/main/java/is/xyz/mpv/preferences/InterpolationDialogPreference.kt` — Configures video interpolation preferences.
- `app/src/main/java/is/xyz/mpv/preferences/ScalerDialogPreference.kt` — Configures video scaler preferences.
- `app/src/main/res/layout/activity_about.xml` — Defines about screen layout.
- `app/src/main/res/layout-land/activity_about.xml` — Defines landscape about screen layout.
- `app/src/main/res/layout/conf_editor.xml` — Defines custom configuration editor dialog.
- `app/src/main/res/layout/interpolation_pref.xml` — Defines interpolation preference controls.
- `app/src/main/res/layout/scaler_pref.xml` — Defines scaler preference controls.
- `app/src/main/res/layout/material_preferences_switch.xml` — Defines styled preference switch row.
- `app/src/main/res/layout/version_dialog.xml` — Defines application version information dialog.
- `app/src/main/res/xml/preferences_root.xml` — Defines the root settings screen structure.
- `app/src/main/res/xml/pref_advanced.xml` — Defines advanced application preferences.
- `app/src/main/res/xml/pref_developer.xml` — Defines developer-focused preferences.
- `app/src/main/res/xml/pref_general.xml` — Defines general application preferences.
- `app/src/main/res/xml/pref_gestures.xml` — Defines gesture behavior preferences.
- `app/src/main/res/xml/pref_ui.xml` — Defines user interface preferences.
- `app/src/main/res/xml/pref_video.xml` — Defines video playback preferences.
- `app/src/main/res/xml/config_file_paths.xml` — Declares permitted app configuration file paths.
- `app/src/main/res/xml/locales_config.xml` — Declares supported application locale configuration.
- `app/src/debug/java/is/xyz/mpv/CodecInfoActivity.kt` — Displays codec capability information in debug builds.
- `app/src/debug/java/is/xyz/mpv/IntentTestActivity.kt` — Provides debug intent testing interface.
- `app/src/debug/res/layout/activity_codec_info.xml` — Defines debug codec information screen.
- `app/src/debug/res/layout/activity_intent_test.xml` — Defines debug intent testing screen.
- `app/src/debug/res/values/strings.xml` — Provides debug-only interface strings.

## Helpers/Core
- `app/src/main/java/is/xyz/mpv/MPVLib.kt` — Wraps mpv engine APIs for application code.
- `app/src/main/java/is/xyz/mpv/Utils.kt` — Provides shared application utility functions.

## Build/CI
- `.github/workflows/build.yml` — Runs the repository’s automated build workflow.
- `app/build.gradle` — Configures Android app variants, dependencies, and build options.
- `build.gradle` — Configures shared Gradle plugins and project build logic.
- `settings.gradle` — Declares Gradle project modules and repositories.
- `gradle.properties` — Sets project-wide Gradle and Android build properties.
- `gradle/wrapper/gradle-wrapper.properties` — Pins the Gradle distribution used by wrapper.
- `gradle/wrapper/gradle-wrapper.jar` — Provides the Gradle wrapper bootstrap binary.
- `gradlew` — Starts builds with the checked-in Gradle wrapper.
- `app/proguard-rules.pro` — Defines app-specific code shrinking and obfuscation rules.

## Top-Level Folders
- `.github/` — Repository automation and contribution configuration.
- `app/` — Android application source, resources, and build configuration.
- `buildscripts/` — Native dependency build tooling; skip by default.
- `docs/` — User, privacy, release, and build documentation.
- `fastlane/` — Store metadata and release media; skip by default.
- `gradle/` — Gradle wrapper configuration and bootstrap files.
