## Visual assert
Using Selenium based test automation you're able to validate that elements exits and are visible, but it's hard to check that a page is displayed the same way as yesterday when you validated the visuals.
We provide two different approaches. The first is a pixel based comparing algorithm. The second is a machine learning based recognition. Both approaches take a screenshot of the page in the moment when they are called. Those screenshots are compared to other images in the first approach or processed by an artificial intelligence.

### Pixel compare
The pixel based approach compares a taken screenshot with a prepared one using different detection algorithms. There is an option to mask certain areas to remove them from the detection. Currently there are three different types for comparison:
 * **exact match**: Does not use any thresholds, checks for exact pixel by pixel match
 * **color fuzzy**: Uses color (Euclidean distance) and pixel difference thresholds that determine when the difference in a block of pixels is a error. First the difference in color between each pixel in a block is checked, if the number of pixels, for which the color difference is too high, exceeds the number limit in one block, those differences are seen as error and marked.
 * **fuzzy**: Only uses a color threshold to determine a layout error. One detected difference will fail the test. Based on a comparison algorithm (Euclidean distance for colors) from http://www.compuphase.com/cmetric.htm  The algorithm is based on experiments with people, not theoretics.
 
This feature is in beta state at the moment. You can check out our unit tests to see how to use it in detail. We will add more documentation on this in the future once the API is final.

#### Configuration
The configuration is done in `config\visualassertion.properties`. Please see [[VisualAssertion.java|https://github.com/Xceptance/neodymium-library/blob/master/src/main/java/com/xceptance/neodymium/visual/image/VisualAssertion.java]] for default values and all configuration possibilities.

| name | value | description |
| ---- | ------------- | ----------- |
| neodymium.visualassertion.algorithm | EXACT, FUZZY (default), COLORFUZZY | the algorithm used for comparison |
| neodymium.visualassertion.tolerance.colors | 0 - 1 (default 0.1) | Tolerance (percentage) for Eucledian color distance of two pixel |
| neodymium.visualassertion.tolerance.pixels | 0 - 1 (default 0.1) | Tolerance (percentage) of pixels of an block that are allowed to differ. Only used for FUZZY comparison mode | 
| neodymium.visualassertion.fuzzy.blocksize.xy | 10 | Side length of a comparison block for the FUZZY algorithm |
| neodymium.visualassertion.onFailure.createDifferenceImage | Boolean (default true) | create a diffence image in grayscale with black background |
| neodymium.visualassertion.trainingsMode | Boolean (default true) | Toggles image comparison trainings mode |
| neodymium.visualassertion.mask.close | Boolean (default false) | Flag whether the masked area shall be increased to better mask content changes that are valid |
| neodymium.visualassertion.mask.close.width | integer (default 10) |  Size of the masking area when a pixel is found to be different when in training mode. Image this as a black stamp in this size. The middle of the stamp is where the difference pixel is, so you get a nice area around it marked to be ignored as well |
| neodymium.visualassertion.mask.close.height | integer (default 10) |  see neodymium.visualassertion.mask.close.width |

#### Demo 
Please see our [[JUnit test cases|https://github.com/Xceptance/neodymium-library/tree/master/src/test/java/com/xceptance/neodymium/tests/visual/pixel]] for more insight on this topic.

### Machine Learning
The machine learning approach uses feature vectors generated with an edge detection algorithms to train a network. While using the training mode the network is improved with every execution. Each training run is counted as positive example. Once you turn off the training mode the execution the taken screenshoot is tested against the network. An unmatched image will result in an assertion error.

#### Configuration
The configuration is done in `config\ai.properties`. Please see [[AiConfiguration.java|https://github.com/Xceptance/neodymium-library/blob/master/src/main/java/com/xceptance/neodymium/visual/ai/util/AiConfiguration.java]] for default values and all configuration possibilities.

The following settings are the most important:




| name | values | description |
|------|--------|-------------|
| neodymium.ai.enabled | true, false | decides if machine learning is enabled |
| neodymium.ai.TRAINING | true, false | turns on the training mode |
| neodymium.ai.WAITINGTIME | x ms | waiting time before an screenshot ois taken to make sure the page is loaded |
| neodymium.ai.USE_COLOR_FOR_COMPARISON | true, false | decides if the color has an effect on the image detection |
| neodymium.ai.INTENDED_PERCENTAGE_MATCH | 0.0 - 1.0| desired percentage value for the self test, until this barrier is confirmed the network will still learn |
| neodymium.ai.PERCENTAGE_DIFFERENCE | 0.0 - 1.0 | procedural value for the difference level used for comparing the screenshots to another  |
| neodymium.ai.LEARNING_RATE | 0.0 - 1.0 | learn speed of the neural network, greater values are for faster learning but the accuracy can decrease with higher values |

#### Demo
We demonstrate how to orchestrate this approach in our example projects [[[Machine Learning Java testcase|https://github.com/Xceptance/neodymium-example/blob/master/src/test/java/posters/tests/smoke/BrowseRandomVisualAssertTest.java]] and [[[Machine Learning Cucumber feature|https://github.com/Xceptance/neodymium-cucumber-example/blob/master/src/test/java/posters/cucumber/features/BrowseRandomVisualAssert.feature]]

In the end visual assertion is realized with the following call.
```java
new AI().execute(Neodymium.getDriver(), "<groupName>", "<networkName>");
```
We recommend using the test case name as "<groupName>" and the name of the asserted page object as "<networkName>" in order to have an comprehensible structure for the test artifacts. You should have a separate network for each page type to prevent that you just train a very complex true.

At first you need to configure your detection properties and activate the training mode. Afterwards you need to run the test case a sufficient time in order to train the networks accordingly. Once this is done you can switch of the training mode and validate that the generated networks cover the validated pages.
