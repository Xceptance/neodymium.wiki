### Basic Information

Test recording is a feature, which is used to create video- and gif recordings of the test execution to be able to visually look into eventual errors. Therefore we have added the following files to the `config` directory:

* `config/video-recording.properties`
* `config/gif-recording.properties`

To properly use this feature it is required to have [ffmpeg](https://ffmpeg.org/) installed.

##

#### properties used for both video- and gif recordings

`enableFilming`
* If `true`, the recording feature is enabled.
* If `false`, the recording feature is disabled and the values of the other properties do not matter.

##

`filmAutomatically`
* If `true`, the recording starts as soon as the browser opens.
* If `false`, the user has to start the recording manually.

Start the recording manually in the test at the desired location via:
`FilmTestExecution.startVideoRecording(String fileName);`

End the recording manually in the test at the desired location via: `FilmTestExecution.finishVideoRecording(String fileName, boolean testFailed);`

* If `testFailed` is `true`, the recording will be added to the allure report.
* If `testFailed` is `false`, the recording will not be added to the allure report, but only if the recording property `appendAllRecordingsToAllureReport` is also set to `false`.

##

`deleteRecordingsAfterAddingToAllureReport`
* If `true`, the recordings get deleted after being added to the allure report
* If `false`, the recordings do not get deleted after being added to the allure report

`appendAllRecordingsToAllureReport`
* If `true`, all recordings are added to the allure report.
* If `false`, only the recordings of failed tests are added to the allure report.

##

`oneImagePerMilliseconds` $\ge$ 0
defines the time intervall in milliseconds in which the photos for the recordings are taken .

`tempFolderToStoreRecording`
defines the directory location where the recordings are saved.

0 $\le$ `imageQuality` $\le$ 1.0
defines the value of the desired image quality percentage.

0 $\lt$ `imageScaleFactor` $\le$ 1.0
defines the scale factor of the image.

`format`
defines the recording format (for video it is `mp4` and for gif it is `gif`).

##

#### properties used for video recordings only

`video.ffmpegBinaryPath`
defines the path to the `ffmpeg` program.

`video.ffmpegLogFile`
defines the path where the logfile is saved.

##

#### properties used for gif recordings only

`gif.loop`
* If `true`, the gif recordings repeat themselves after finishing.
* If `false`, the gif recordings do not repeat themselves after finishing.