# Android - Basic UI
> Android offers a wide assortment of UI elements.
>> Some are part of the Android SDK.\
>Others come from third-party libraries.

## 1. Widgets
![enter image description here](https://lh3.googleusercontent.com/denFQQcc992RkkTz-B2SVvUv7q3YMbgXFQRqbVyPVgAdzxn2WT1c6FjUwyptB4TCBgmBo1tR50nf)

#### *Example*
![enter image description here](https://lh3.googleusercontent.com/KN27p2mvN4b0qhiD8s0unxlOdOp4EgPt7wUXtZvEAsuMDU_Pqj6wBiveWGOIivzdUln2GHeXAqfe)
- Here, we see:
  -  A vertically-scrolling list, with rows containing two pieces of text and an icon.
  - A search field, with a magnifying glass icon and a space to type in a search term, contained in a rounded rectangle.
- From a `coding standpoint`, widgets extend from a `base class` named **`android.view.View`**.

## 2. Containers
- Containers are a way of organizing multiple widgets into some sort of structure.
  - Widgets do not naturally line themselves up in some specific pattern - we have to define that pattern ourselves.
- In most GUI toolkits, a container is deemed to have a **`set of children`**:   
   - Those children are widgets.
   - Or sometimes other containers.
- Each container has its `basic rule` for how it lays out its children on the screen, `possibly customized by requests from the children themselves`.
- From a `coding standpoint`, containers extend from a `base class` called **`android.view.ViewGroup`**.

## 3. Attributes
- Widgets have attributes that `describe how they should look and behave`.
- **In a layout resource**, these are literally XML attributes on the widget's element in the file.
- **At runtime from Kotlin/Java**, there are corresponding getter and setter methods for manipulating this attribute.\
&nbsp;
- For example, widgets and containers have a "visibility" attribute. This is set by:
   - **`android:visibility`** attribute in a layout resource.
   - **`setVisibility()`** in Java.
   - **`visibility = `** in Kotlin.

### 3.1 Widget IDs
- Most widgets and containers in a layout resource will have an ID associated with them, by means of an **`android:id`** attribute. This serves two rules:
   1. It allows you to reference that widget from within the layout file, for **`relative positioning rules`** (e.g., put that Button below that Button).
   2. It allows you to reference that widget from **`Java/Kotlin code`**.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/NuaLLtfojSeFw9DHMEDlFDc0aBHqSHYpPu5H9inA3psabAmGC9-MA8PwiLRJTwOEr19-2TpBh1vV)

- **<u>Note 1:</u>** usually, we use the `@+id/...` as the id value, where the `...` represents the `locally-unique name for the widget`.
- **<u>Note 2:</u>** You may find **`android:id`** values that lack the `+` sign (e.g., @id/postalCode) - this just means that elsewhere else in the same layout resource, there will be one for the same ID value, but with the `+` sign.

### 3.2 Size, Margins, and Padding

    Size

- Sometimes, that size will be dictated by what is `inside of the widget`.
- Sometimes, that size will be dictated by the size of `whatever holds the widget`, where the widget wants to take up all `remaining width and/or height`.\
&nbsp;
- **android:layout_width="wrap_content" and android:layout_height="wrap_content"** tells Android "please size this based on whatever is inside of it.
    - With a `label`, whatever is inside of it is the text that should be displayed.
    - With a `container`, whatever is inside of it is the set of children that it manages. 
***

    Margins
- As with CSS, margins provide `separation between a widget and anything adjacent to it (e.g., another widgets, edges of the screen).`
- Margins are designed to help prevent widgets from running right up next to each other, so they are visually distinct.
***

    Padding
- As with CSS, padding provides `separation between the contents of a widget and the widget's edges`.
- This is mostly used with widgets that have **`some sort of background`**, like a button, so that the contents of the widget (e.g., button caption) does not run right into the edges of the button, once again for visual distinction.

## 4. Introducing the Graphical Layout Editor
![enter image description here](https://lh3.googleusercontent.com/E44_RHve7k2tjhTLcLxwPvvAHMdIYJpj_FpwFnAsSDKJHZnWjmd0eOrevFFXlzF54CACInlMAkll)
### 4.1 Palette
![enter image description here](https://lh3.googleusercontent.com/_PiQNP234RB3BtxrbUOPNm4QL0EbIRUa-mYFtoY45-tS27oorIo7OH7AAos_P91ybqvPqH2yR0kV)

- **<u>Option 1:</u>** all sorts of widgets and containers that you can drag and drop that are divided into categories:
    - Common.
    - Text.
    - Buttons.
    - Widgets.
    - Layouts.
    - Containers.
    - Google.
    - Legacy.
- **<u>Option 2:</u>** few not strictly widgets or containers but rather other sorts of XML elements that you can have in a layout resource (e.g., **\<fragment>**, **\<requestFocus>**).
- **<u>Option 3:</u>** Some - such as the **`RecyclerView`** - are from libraries and may have a "download" icon adjacent to them to help illustrate that.

### 4.2 Preview
![enter image description here](https://lh3.googleusercontent.com/Lbda-iL7oOiX71F1Ppw_NDXFrqML59MKJIvdm5dCEKlRuOQgWfrwW440Swxd-m6GY4nSqBPeTaNB)
- The one on the **`left`** is a preview of what your UI should resemble, if this layout were used for the UI of an activity.
- This pours your layout source file contents into a **preview frame** that has aspects of a regular Android device, such as the **navigation bar** at the bottom and the **status bar** at the top.

### 4.3 Blueprint
![enter image description here](https://lh3.googleusercontent.com/BCqnT72B9e_NgXA73xa92qZauZxE0yN3urYxAV6vtFW1u8QxS9fY5RcCxQ-euJtHThwZ4POOAmIy)

- The one one the **`right`** also visually depicts your layout resource.
- However, rather than showing you a preview of what your UI might look like, it:
  -  Visually represents `what widgets and container classes` you are using.
  - And for `some types of containers`, it will show you some of the `sizing and positioning rules` that you are using for children of that container.

### 4.4 Preview Toolbar
- It is a **`bi-level toolbar`** that allows you to **configure** various aspects of the preview and blueprint appearance and behavior.

#### 4.4.1 Upper Left Toolbar
![enter image description here](https://lh3.googleusercontent.com/eshQMTuY7NdV59MibxKWW3o1Bys9ypZO0TA-fIDnS287_YhRSQUp0hsEs6udXtM32gMq7Q0Iz2U_)
- From left to right, the upper left portion of the toolbar contains:
   - A **`drop-down`** to toggle whether you see the preview, the blueprint, or both.
   - A **`toggle`** to control whether you are seeing the layout as applied to `portrait` or `landscape` perspective.
   - A **`drop-down`** to choose what `device size` and `resolution` should be used for the preview, culled from your `emulator images` and the `available device definitions`.
   - A **`drop-down`** to choose what `API level` should be used for the simulated UI of the preview.
   - A **`button`** to choose what `theme` to use for presenting the UI of the preview.
   - A **`button`** to choose what `language` to use for determining which if your string resources gets used in the preview.

#### 4.4.2 Upper Right Toolbar
![enter image description here](https://lh3.googleusercontent.com/y3sSgrEm2E5eSANLwFIWxsB-N1YhhJJGTKY7WzpccuFYrEPSIxavQ53O9O5ji06fGtbtN15GtPLo)
- Zoom controls 
- A button to reset the zoom to fill the are available for the preview and/or blueprint.
- An "info" icon indicating if there are any warnings or errors associated with your layout resource.

### 4.5 Component Tree
![enter image description here](https://lh3.googleusercontent.com/tAOSVpXNIFDoPiQj8x8cn6lSR4wgpAAsRISIrjF33Gm3DrYqvSfFUDMcHaBpb1Zj2BidpTv6vRcg)
- This gives you a full tree of all of the widgets and containers inside of this layout resource.
- It corresponds to the **`tree of XML elements`** in the layout resource itself.

> Clicking on any item in the component tree:
> >Highlights it in both the preview.\
> And blueprint views.\
> Plus it switches to that widget or container for the attributes pane.

### 4.6 Attributes
![enter image description here](https://lh3.googleusercontent.com/QfpGQfYYmITIcKADntIiOnYbMJGYPCDSj9JRgo2GoJwsiKST7KKFDc10MwDTOAGnpJkI_g61t9vQ)
- This is divided into sections.
   - **(1)** "All Attributes" section - lists all available attributes for this widget.
   - **(2)** "Declared Attributes" section.
   - **(3)** "Layout" section.
   - **(4)** "Common Attributes" section.

## 5. TextView
> Like in most GUI toolkits, labels are bits of `text not editable directly by users`.
- Typically, they are used to identify adjacent widgets 
   - (e.g., a "Name: " label before a field where one fills in a name).
- Or display other text of relevance to users.
   - (e.g., messages in pop-up dialog).\
&nbsp;
- <u>Option 1:</u> you can create instances of **TextView** in your Java or Kotlin code by invoking a constructor, then use **`setText()`** methods to set the text to be displayed by the **TextView**.
- <u>Option 2:</u> you can add a TextView element to the layout, with an **`android:text`** attribute to set the text of the label itself.

### 5.1 Example Usage

![enter image description here](https://lh3.googleusercontent.com/TY60pdqTfSUNKcF1hBkZWalcKuFML2NqKcw6X6tZjTZugFQufpl9LmTqu2GjROlCQ1n2c4Z4lLvq)

- A TextView displays some text, set up by the **`android:text`** attribute.
- Because of the `wrap_content values` for the `android:layout_width` and `android:layout_height` attributes, the size of the TextView will be determined by:
   - The text we are putting in it (android:text).
   - The font size of that text (android:textSize).
   - The font style of that text (android:textStyle).
   - Any padding we put in it (android:padding).

### 5.2 Using the Layout

##### *Kotlin*
```kotlin
package com.mariamaged.simpletext

import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle

class MainActivity : AppCompatActivity() {
	override fun onCreate(savedInstanceState: Bundle) {
		super.onCreate(savedInstanceState)
		setContentView(R.layout.activity_main)
}
}
```
##### *Java*
```kotlin
package com.mariamged.simpletext;

import androidx.appcompat.app.AppCompatActivity;
import androidx.os.Bundle;

public class MainActivity extends AppCompatActivity {
	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_main);
	}
}
```

### 5.3 Notable TextView Attributes
1. **`android:typeface`** to set the typeface to use for the label (e.g., monospace).
2. **`android:textStyle`** to indicate that the typeface should be made **bold**, *italic*, or ***bold and italic (bold_italic).***
3. **`android:textColor`** to set the color of the label's text. 
   - In RGB hex format (e.g., #FF0000 for red).
   - ARGB hex format (e.g., #88FF0000 for a translucent red).
   - Or as a reference to a color resource (e.g., @color/colorAccent).


## 6. Button
> Button is a subclass of TextView, so everything discussed in terms of formatting the face of the Button still holds.

## 6.1 Example Usage
![enter image description here](https://lh3.googleusercontent.com/Z0cj_9THRIWbwEz81mKqbO-1U7eKdQPYtU4UMHc79a6mThxGZLxG-fuEn283JNDkM9eKvI-GdN-F)
- **Primary differences:**
   - The **`android:id`** is now showElapsed.
   - We skip the **`android:padding`** and **`android:textStyle`**, to adopt the standard look for buttons.
   - We skip the **`android:text`** that normally would be here, as we are going to provide the text `at runtime` via our `Java or Kotlin code`.
   - We have a **`tools:text`** attribute that provides the text that will appear in the `graphical layout editor`, since we are not providing **`android:text`** in the layout itself.

## 6.2 Tracking Button Clicks
> We want to show the time since the activity was displayed in the button caption,

> Tapping the button should update the caption to show the now-current elapsed time.
- This implies that:
   - We can find when the button is clicked.
   - We can set the `android:text` attribute at runtime with a generated value.

### 6.2.1 The Classic Way
1. To call **`findViewById()`** on the Activity to retrieve widgets loaded from your layout.
2. To call **`setOnClickListener()`** on the Button to register an **OnClickListener**, whose **`onClick()`** method would get control when the user clicked the button.

#### *Java*
```java
package com.mariamaged.simplebutton;

import android.os.Bundle;
import android.os.SystemClock;
import android.widget.Button;
import androidx.appcompat.app.AppCompatActivity;


public class MainActivity extends AppCompatActivity {
	private Button showElapsed;
	private long startTimeMs = SystemClock.elapsedRealtime();
	
	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_main);
		showElapsed = findViewById(R.id.showElapsed);
		showElapsed.setOnClickListener(v -> updateButton());
		updateButton();	
	}

	void updateButton() {
		long nowMs = SystemClock.elapsedRealTime();
		String caption = getString(R.string.elapsed, (nowMs - startTimeMs) / 1000);

	    showElapsed.setText(caption);
}
}
```
- In **`onCreate()`**:
   1. We first call **`setContentView()`** to tell the activity to display the UI that we have defined in the **activity_main** layout resource.
   2. After that, we call **`findViewById()`**, which will look in the widgets defined from that **activity_main** resource for one with an **`android:id`** value of `showElapsed`.
   3. We `hang` onto that in a Button field named showElapsed, so we do not have to keep looking it up via **`findViewById()`**.\
&nbsp;
 - Then, we call **`setOnClickListener()`** on the Button.
    1. Here, we are using a **Java lamda expression** that Java will convert into an **OnClickListener** for us.
    2. With the body of the lamda expression being the body of the  **`onClick()`** method and being called when the user clicks the button.
    3. There, we call an **`updateButton()`** method, which we also call from **`onCreate()`**.\
&nbsp;
- **`updateButton()`** uses **`SystemClock.elapsedRealTime()`** to get the number of milliseconds that have elapsed `since the device booted`.
   1. **SystemClock** is a class supplied by the Android SDK that returns various time values that are tied to device activity.
   2. We use that same **`elapsedRealTime()`** method to populate a startTimeMs field in the activity, which will record when the activity was displayed.
   3. Hence, the number of milliseconds between the activity being displayed and now is a matter of subtracting `startTimeMs` from `nowMs`.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/vXvifpb61hRKKmcRUpDSIfI7SP0kbxouiZ6eEFr29Q0zYlRjhwosdi8xUc4WBlCi4svWoPGcK-He)\
&nbsp;
- **`getString()`** returns the value of a string resource, given the ID of that string resource.
       1. String resources support the same placeholder patterns as does Java's **`String.format()`** method, which is largely the same as what you might use in C/C++ development.
        2. Here, **%d** says "we will supply an integer to fill in here".\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/gMMcIrxW5hsfhoCzU1cs0Z8S2wpPPrrdqDHxiesnlIsRXWk1_FlRZdLRfAlZqw_gV-NKZmmI2Ky-)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/YUdUZQmsXU-j3-8gbkw5B8Dymz1q1zx998ElwALIx5FFVC-AQXkiBdyOdOSdeCLqVJYtqOz-NJKH)

> Note that the Button changes size as the caption changes length.
> > That is because Button uses `wrap_content` for its width, so as the content changes, so will the Button width.

#### *Kotlin*
```kotlin
package com.mariamaged.simplebutton

import android.os.Bundle
import android.os.SystemClock
import androidx.appcompat.app.AppCompatActivity
import kotlinx.android.synthetic.main.activity_main.*

class MainActivity : AppCompatActivity() {
	private val startTimeMs = SystemClock.elapsedRealtime()

	override fun onCreate(savedInstanceState: Bundle?) {
		super.onCreate(savedInstanceState)
		setContentView(R.layout.activity_main)
		
		showElapsed?.setOnClickListener{ updateButton() }
		updateButton()
	}

	private fun updateButton() {
		val nowMs = SystemClock.elpasedRealtime()
		val caption = getString(R.string.elapsed, (nowMs - startTimeMs) / 1000)
		showElapsed?.text = caption
	}
}
```
- One of the plugins that a Kotlin project gets by default is **`kotlin-android-extensions`**.
- One thing that we get from this plugin is **"Kotlin synthetic accessors"**.
  - The effect is that we can add an **import statement** that references our layout resource (`import kotlinx.android.synthetic.main.activity_main.*`, referencing the activity_main resource).
  - With that, we get **`properties`** for each of the **`named widgets`** in the layout, such as showElapsed property.
  - Under the covers, generated code will perform the **`findViewById()`** call for us.
 - Those properties return **`nullable Kotlin types`**, as it is possible that we screwed up and are asking for widgets from the wrong layout.
 - So, when we call functions on it - such as setOnClickListener()  - we need a safe call (e.g., showElapsed?.setOnClickListener(), showElapsed?.text).

> Once again, we use a lamda expression to provide the View.OnClickListener implementation.

### 6.2.2 The Legacy Way
- Some really old samples will use a slightly different approach:
   - Have some Java method on the activity that returns **`void`**, takes a **`View`** as a parameter, and is **`public`**.
   - Have an **`android:onClick`** attribute on the **Button**, where the value of this attribute is the name of that Java method.
> Android would then call that method when the user clicks the Button.

 ## 7. The Curious Case of the Missing R
 - The R class gets code generated by the IDE and build tools based on our current roaster of resources.
 - Each resource gets a corresponding R values based on the type of the resource (R.layout, R.id, R.string, etc), and the name of the resource (R.layout.activity_main, R.id.showElapsed, R.string.elapsed, etc.).

> Sometimes, when you are working on your Java or Kotlin code, you will run into cases where you `cannot seem to use the R class to reference your resources`. There are two main scenarios:
 1. The IDE says that it does not know what R is.
 2. The IDE says that it know what R is but does not recognize a particular resource that you are typing to reference (e.g., you have **`R.layout.foo`**, and either **`layout`** or **`foo`** are reported as not being recognized).

### 7.1 Where R Lives
- If you try referencing R, and Android Studio complains that it does not know what **R** is, consider whether `your class` is in a `different package` than the one defined in the **\<manifest>** element.
   - If it is, you will need to add an import statement to pull in your R class.

### 7.2 When R is Created
- R is created as part of building your project.
- To allow `code-completion` and other `assistance features` of Android Studio to work, R gets re-created whenever you **`add`**, **`rename`**, or **`remove a resource`**, as R in an "index" of all the resources in your app.
> However, occasionally, you will use some features of Android Studio that happens to add, rename, or remove a resource, but Android Studio **`fails to regenerate`** that R class.
- **Conclusion:** If Android Studio knows what R is but does not recognize some particular resource, try manually building the project, via **Build > Rebuild Project** from the Android Studio main menu.  This forces R to get regenerated, and it may clear up your problem.

### 7.3 When R is Not Created
- Sometimes, though, Android Studio does not know what R is because R is missing entirely.\
&nbsp;
- If there is some *bug* in your `resources` - or, as it turns out, if there is some *bug* in your `manifest` - R may not be regenerated.

- **Conclusion:** If you manually build the project - again, via **Build > Rebuild project** from the Android Studio main menu - you should get a build error telling you exactly what resource is flawed, so you can try to fix it.