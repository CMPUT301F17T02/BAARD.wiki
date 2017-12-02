The BAARD Habit Tracker app uses code from external libraries. Here is a list of what has been used  and why.

[AppCompat Support v7](https://developer.android.com/topic/libraries/support-library/packages.html#v7-appcompat): This library was used to add support for the action bar in the app. It supports the design for the user interface. 

[Support v4](https://developer.android.com/reference/android/support/v4/app/package-summary.html) & [Support Design v26 ](https://developer.android.com/topic/libraries/support-library/revisions.html#27-0-1): These libraries are used to support the design of apps for android API 4 or later. BAARD Habit tracker uses API 26. 

[Constraint Layout v1.0.2 ](https://developer.android.com/training/constraint-layout/index.html): Constraint Layout was used in many activities and fragments in the app to create large and complex layouts with no nested view groups. 

[Google Play Services Maps v9.8.0](https://developers.google.com/android/reference/com/google/android/gms/maps/package-summary): This library was used to utilize the Google Maps Android API classes for the map activity in the app. 

[Recyclerview v7](https://developer.android.com/topic/libraries/support-library/packages.html#v7-recyclerview): Used to efficiently display large data sets by providing a limited window of data items in the recyclerview.

[Support Vector Drawable v26](https://developer.android.com/topic/libraries/support-library/packages.html#vector): Used in the app to provide support for static vector graphics. Used for the statistics of the habits.

[Robotium Solo v5.6.3](https://github.com/RobotiumTech/robotium): This library was used to implement user interface testing in the application. 

[Gson v2.8.2](https://www.javadoc.io/doc/com.google.code.gson/gson/2.8.2): This library was used to be able to load from and save to a local file when the user is not connected and is in offline mode so the user can still create, edit, and view their habits. 

[Android Graphview v4.2.1](https://github.com/appsthatmatter/GraphView): This library is used to set up and view the graphs when viewing the habits and looking at the statistics for the habit events.

[MPAndroidChart v3.0.2](https://github.com/PhilJay/MPAndroidChart/releases): Implemented to use the pie charts when viewing the habits.

[Junit v4.12](https://github.com/junit-team/junit4/blob/master/doc/ReleaseNotes4.12.md): The unit testing in the app uses the Junit library.

[Jest Droid v2.0.1](https://github.com/searchbox-io/Jest/tree/master/jest-droid): This library is used for elastic search to work with the server.