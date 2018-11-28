When working with rich media apps, it's common to have to provide audio and video assets to be used in your app. These types of files don't fit into a defined resource type, such as layout or drawable, you instead have two options for how to include them in your project. The first option is to use the assets folder. The assets folder allows you to add resource files to your app of any type and access them by name using streams. These files are very easy to access for simple input, but they don't play nicely with the audio and video playback classes. The other option, and the one we'll be using, is to place your files in the "raw" resource directory.


RAW resources

However, since raw resources can be any type of file, openRawResource() returns an InputStream which can be used to read in the data from the file as needed. InputStreams will be covered in a later chapter, but for now, think of them as a data stream of the resources content.


Accessing raw resources through the Resources object works well enough for binary or specially formatted text files, but there's another way to access raw resources that works better for audio and video

The following example shows both URI types for accessing a file named "demo.mp4" from the raw resource directory using a URI.
String uri1 = "android.resource://" + getPackageName() + "/raw/demo";

String uri2 = "android.resource://" + getPackageName() + "/" + R.raw.demo;

Add Raw folder

![](https://github.com/Omar-0/AndroidCertificationWorkout/blob/master/Screen%20Shot%202018-11-28%20at%203.13.17%20PM.png)


Assets

Differences: If you need access to original file names and file hierarchy, you might consider saving some resources in the assets/ directory (instead of res/raw/). Files in assets/ are not given a resource ID, so you can read them only using AssetManager.



References from

https://joshuadonlan.gitbooks.io/onramp-android/content/getting_started/raw_resources.html
https://acadgild.com/blog/load-mp3-resource-raw-folder
