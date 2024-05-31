## Why to use/ Impact/ Description

A video or gif recording of your test execution shows you how it navigates the tests you designed and visually look into eventual erros. This allows you to review your tests in action and uncover areas that may need some improvement.
Before you enable video recording, make sure to review the following basics:
	▪	There is one recording per testcase  saved as .mp4 or .gif
	▪	Neodymium records the entire viewport of the browser that executes your tests.
	▪	Consider your disk space. If you run hundreds of TestCases on one machine, this machine must have enough disk space to store the recordings. Keep in mind that each recording is stores inside the defined folder and if enabled inside the allure report as well ! 

## How to use/ Configuration

To use recording we have added the following files to the `config` directory:

* `config/video-recording.properties`
* `config/gif-recording.properties`

In each one of them define the properties as you desire the recording. A full list of the properties and what they do is to be found at the bottom of this page.

#### Remark:
To properly use video recording it is required to have [ffmpeg](https://ffmpeg.org/) installed.

## Integration in Allure report
Take a load of your feet. Recording is added to the report automatically. 
All you have to define is, if the recordings are saved separately in a defined folder (`tempFolderToStoreRecording`) AND the report or just once. 
And the ball is in your court if all recordings are added to the report or on failure only via `appendAllRecordingsToAllureReport`. 

## Properties

| Property | where to use | Format | Description |
| -------- | --------- | --------- | --------- |
| enableFilming | gif & video | bool | To be set, to enable recording, if false all other recording properties are ignored |
| filmAutomatically | gif & video | bool | Defines, if recording starts automatically when browser is opened or recording is startes manually |
| FilmTestExecution.startVideoRecording(String <fileName>); | gif & video | String | Starts the recording manually in the test at the desired location |
| FilmTestExecution.finishVideoRecording(String <fileName>, boolean <testFailed>); | gif & video | String | Ends the recording manually in the test at the desired location. If `testFailed` is `true`, the recording will be added to the allure report. For `false`, the recording will not be added to the allure report, but only if the recording property `appendAllRecordingsToAllureReport` is also set to `false`. |
| deleteRecordingsAfterAddingToAllureReport | gif & video | bool | Deletes recording in recording folder after adding to allure report to save space |
| appendAllRecordingsToAllureReport | gif & video | bool | Defines which recordings are added to the report, For false only failures are added. |
| oneImagePerMilliseconds $\ge$ 0 | gif & video | Int | Defines the time intervall in milliseconds in which the photos for the recordings are taken |
| tempFolderToStoreRecording | gif & video | String |  Defines the directory location where the recordings are saved |
| 0 $\le$ `imageQuality` $\le$ 1.0 | gif & video | double | Defines the value of the desired image quality percentage |
| 0 $\lt$ `imageScaleFactor` $\le$ 1.0 | gif & video | doublr | defines the scale factor of the image |
| format | gif & video | String | defines the recording format: `mp4` or `gif` |
| video.ffmpegBinaryPath | video | string | defines the path to the `ffmpeg` program |
| video.ffmpegLogFile` | video | string | defines the path where the logfile is saved |
| gif.loop | gif | bool | Defines to repeat recording by themselves after finish |
