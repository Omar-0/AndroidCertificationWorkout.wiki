I will begin with the Android RoomDatabase because it requires adopt a different architecture

So we need to store the list upon app restart. Persistent data that can be apllied by an sqlite

Item will be an object with the required string or word and with the checked value.

I create a Item class with Comparator and Comparable custom implementations to be able to sort by the natural alphabetical order of the string value, just in case if needed.

The sort and order will be implemented by the view only, so Item can be an entity on our db

To implement Android RoomDatabase we need Android Architecture Components, newest Android API features that are also topics for the exam
I Take as base the tutorial at: https://codelabs.developers.google.com/codelabs/android-room-with-a-view/#0

The implementation of the next topics are on Room branch

Define data using Room entities
Access Room database with data access object (DAO)
Observe and respond to changing data using LiveData
Use a Repository to handle data operations

Insertion of duplicated data was implemented outside from database for simplicity.
