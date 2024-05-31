## Why to use/ Impact/ Descrition

Test recording is a feature, which is used to create video- and gif recordings of the test execution to be able to visually look into eventual errors. Therefore we have added the following files to the `config` directory:

* `config/video-recording.properties`
* `config/gif-recording.properties`

To properly use this feature it is required to have [ffmpeg](https://ffmpeg.org/) installed.

## How to use/ Configuration

## Integration in Allure report

## Properties

| Property | where to use | Format | Description |
| -------- | --------- | --------- | --------- |
| enableFilming | gif & video | bool | To be set, to enable recording, if false all other recording properties are ignored |
| filmAutomatically | gif & video | bool | Defines, if recording starts automatically when browser is opened or recording is startes manually |
| FilmTestExecution.startVideoRecording(String fileName); | gif & video | --------- | Starts the recording manually in the test at the desired location |
| FilmTestExecution.finishVideoRecording(String fileName, boolean testFailed); | gif & video | --------- | Ends the recording manually in the test at the desired location. If `testFailed` is `true`, the recording will be added to the allure report. For `false`, the recording will not be added to the allure report, but only if the recording property `appendAllRecordingsToAllureReport` is also set to `false`. |
| deleteRecordingsAfterAddingToAllureReport | gif & video | bool | Deletes recording in recording folder after adding to allure report to save space |
| appendAllRecordingsToAllureReport | gif & video | bool | Defines which recordings are added to the report, For false only failures are added. |
| oneImagePerMilliseconds $\ge$ 0 | gif & video | --------- | Defines the time intervall in milliseconds in which the photos for the recordings are taken |
| tempFolderToStoreRecording | gif & video | --------- |  Defines the directory location where the recordings are saved |
| 0 $\le$ `imageQuality` $\le$ 1.0 | gif & video | --------- | Defines the value of the desired image quality percentage |
| 0 $\lt$ `imageScaleFactor` $\le$ 1.0 | gif & video | --------- | defines the scale factor of the image |
| format | gif & video | --------- | defines the recording format: `mp4` or `gif` |
| video.ffmpegBinaryPath | video | string | defines the path to the `ffmpeg` program |
| video.ffmpegLogFile` | video | string | defines the path where the logfile is saved |
| gif.loop | gif | bool | Defines to repeat recording by themselves after finish |
