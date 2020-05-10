# Android - RecyclerView
## 1. The Challenge: Memory
![enter image description here](https://lh3.googleusercontent.com/hWMWDMPohccF_hgLow6g6e4tfjmyVvmJ-FvwBUutKyg5APFuZdbbHcCHRxE73qIGqzpLw45FLnDq)
- Here, we have a vertically-scrolling list of items.
   - Each item appears to have an **ImageView** and a *pair* of **TextView** widgets.
- This happens to be from the Settings app on **Android 9.0** device.\
&nbsp;
- Each widget- TextView, Button, RecyclerView, etc.-takes up around `1KB` of memory, not counting its `content` (text, image, whatever).
- On Android, the amount of memory your app can use is limited.
    - On very old or very cheap devices, it might be as little as `16MB`, though higher values (e.g., `32MB`, `48MB`) are bit more common today.
    - Having *`one screen`* use several MB of memory will be a problem for apps that have a lot of screens, particularly if many of those screens will have their own long lists.

## 2. Enter RecyclerView
> RecyclerView, on its own, does very little other than help manage view recycling (e.g. row recycling of a vertical list).
- It delegates almost everything else to other classes, such as:
   - A **layout manager**, responsible for organizing the view into various structures (vertical list, grid, staggered grid, etc.).
   - An **item decorator**, responsible for applying `effects` and `light positioning` to the views, such as adding divider lines between rows in a vertical list.
   - An **item animator**, responsible for `animated effects` as the model data changes.

> Through "adapter" and "viewholder" classes, we teach RecyclerView what should go into the list rows, grid cells, or whatever.
>> RecyclerView then handles the `scrolling` and `recycling` for us.

## 3. A Trivial List
![enter image description here](https://lh3.googleusercontent.com/yac5a0xYCcLcRG4bUjfn3gEowW0vwvAzclFz1QCtIGXLZCN6xA895gjHO7JXEETT59wQHiQZY2zj)

## 4. Dependency
![enter image description here](https://lh3.googleusercontent.com/ImDN3w-OJZZJqKPH-EW2O5aOHlR3yzTPL-LCQO3gNv-7bWgTkuBGAC-NCnVcglSgmwIBg5eun8rQ)
- Elsewhere, you may seem references to **com.android.support:recyclerview-v7**.
  - That library offers the same **`RecyclerView`**, but is part of the older **Android Support Library**.

## 5. The Layouts
### 5.1 The Activity Layout
![enter image description here](https://lh3.googleusercontent.com/52fLZAQu1fLa9sBLofBwhRL6HmHJQ0QB1CiVfCzwmrTiOifR_i4TXjBkJZsIn-Rkzk9nV_GarfMf)
- As with ConstraintLayout itself, RecyclerView needs to have its `fully-qualified class name in the layout resource XML`, which is why we have **\<androidx.recyclerview.widget.RecyclerView>** element instead of simply a **\<RecyclerView>** element.
> Otherwise, RecyclerView is just an ordinary thing that we can size and position.
> > Here, we have it set to fill the ConstraintLayout, excluding 8dp of padding that the ConstraintLayout applies.
- **<u>Note:</u>** RecyclerView knows how to scroll, so we do not need to wrap RecyclerView in a ScrollView.

### 5.2 The Row Layout 
![enter image description here](https://lh3.googleusercontent.com/vdIy9QRhpRtawaOWLyV-QjfSmrtZZWrSD8etFPUX3E0HHooJl6uzvtVMQ73W7m60p5f0yIKMzknk)
- Once again, our root is the **ConstraintLayout**: this time with two children: a TextView and a View.
- **View:**
   - View is literally referring to `android.view.View`, the root class of all widgets and containers.
   - View is not used all that often, as it does not render anything in the foreground: no text, no image, etc.
   - However, it can have a `background color`, so the primary usage of View is for *lines*, *boxes*, and other shaded areas that have no children.
   - In this case, we are using it for the `color swatch` seen on the `left side` of the row.
- **TextView:**
  - It will be used to show the hexadecimal number that we randomly generate and are using for that color.
  - `android:textAppearance` is an attribute that sets a bunch of things at once: text size, text style, etc.
  - In particular, our value **(?android:attr/textAppearanceLarge)** is a reference to a standard text appearance from our app's **theme**.
   - For now, we know that it will give us a standard "large" text appearance.
- **ConstraintLayout:**
   - The ConstraintLayout has three attributes that we have not used before:
   1. `android:background="?android:attr/selectableItemBackground"`.
       - android:background says "this is what the background of this thing should be".
       - The default background for a container like ConstraintLayout is `transparent`.
       - In this case, we are replacing that with something that we are pulling from our theme which will apply a `selectable background`.
       - If you `tap` on a row in the list, you will see a `ripple effect` - this comes from the "selectable" background.
   2. `android:clickable ="true" and android:focusable="true"`.
      - By default, container classes like ConstraintLayout are `non-interactive`, so they ignore any *`touch`* or *`key events`*.

## 6. The Code
#### *Kotlin*
```kotlin
import android.os.Bundle  
import androidx.appcompat.app.AppCompatActivity  
import androidx.recyclerview.widget.DividerItemDecoration  
import androidx.recyclerview.widget.LinearLayoutManager  
import kotlinx.android.synthetic.main.activity_main.*  
import java.util.*  
  
class MainActivityMaria : AppCompatActivity() {  
    private val random = Random()  
    override fun onCreate(savedInstanceState: Bundle?) {  
        super.onCreate(savedInstanceState)  
        setContentView(R.layout.activity_main)  
  
        items.apply {  
 layoutManager = LinearLayoutManager(this@MainActivityMaria)  
            addItemDecoration(DividerItemDecoration(this@MainActivityMaria, DividerItemDecoration.VERTICAL))  
            adapter = ColorAdapter(layoutInflater).apply {  
			 submitList(buildItems())  
            }  
 }  }  
  
    private fun buildItems() = List(25) { random.nextInt() }  
}
```
#### *Java*
```java
import android.os.Bundle;  
  
import androidx.appcompat.app.AppCompatActivity;  
import androidx.recyclerview.widget.DividerItemDecoration;  
import androidx.recyclerview.widget.LinearLayoutManager;  
import androidx.recyclerview.widget.RecyclerView;  
  
import java.util.ArrayList;  
import java.util.List;  
import java.util.Random;  
  
public class MainActivityMariaa extends AppCompatActivity {  
  private final Random random = new Random();  
  
  @Override  
  protected void onCreate(Bundle savedInstanceState) {  
        super.onCreate(savedInstanceState);  
        setContentView(R.layout.activity_main);  
  
        RecyclerView items = findViewById(R.id.items);  
        ColorAdapter adapter = new ColorAdapter(getLayoutInflater());  
  
        items.setLayoutManager(new LinearLayoutManager(this));  
        items.addItemDecoration(new DividerItemDecoration(this, DividerItemDecoration.VERTICAL));  
        items.setAdapter(adapter);  
    }  
  
  private List<Integer> buildItems() {  
        ArrayList<Integer> result = new ArrayList<>(25);  
        for(int i = 0; i < 25; i++)  
            result.add(random.nextInt());  
        return result;  
    }  
}
```

## 7. The Layout Manager
> One thing that we need to teach the RecyclerView is what sort of look we want to have in general.
- In this case, we want a `vertically-scrolling` list.
   - For that, we can use a **LinearLayoutManager**.
- If you do not want a vertically-scrolling list, you could use:
   - **GridLayoutManager**, which implements a `two-dimensional` `vertically-scrolling` list.
   - **StaggeredGridLayoutManager**, which implements a "staggered grid", which has columns of columns, but where the cells do not have to all have the same size.
- In addition, it is possible to create your own **`RecyclerView.LayoutManager`**, or use ones from third-party libraries.

## 8.0 The Divider
- The primary one offered by the RecyclerView library is **DividerItemDecoration**, which draws a `thin line` for you.
- DividerItemDecoratio can be used both for the normal *`vertically-scrolling list`* and for the less-common *`horizontally-scrolling list`*.
   - Hence, we need a way to tell DividerItemDecoration which way to draw the divider line.
   - For *`vertically-scrolling`* list, we need a divider configured for each list, so we pass **DividerItemDecoration.VERTICAL**.

## 9. The Data 
- The data that we want to depict in the list is a `roaster of 25 random numbers`.
- `buildItems()` is called from `onCreate()` and will be used to `populate` our **RecyclerView.Adapter**.

## 10. The ViewHolder
> Each RecyclerView is associated with `one` or `more` implementations of **RecyclerView.ViewHolder**.
- Each `instance` of `ViewHolder` class *wraps* `one piece of data` (in our case, one random number) and *ties* it to one `visual representation` of that data.
   - However, courtesy of recycling, a ViewHolder will get **reused**.
   - As the user scrolls, and items scroll off the screen, their associated ViewHolder objects will need to be associated with new pieces of data that are to be scrolled on the screen.

#### *Kotlin*
```kotlin
import android.view.View  
import android.widget.TextView  
import android.widget.Toast  
import androidx.recyclerview.widget.RecyclerView  
import kotlinx.android.synthetic.main.row.view.*  
  
class ColorViewHolderMaria(val row: View) : RecyclerView.ViewHolder(row) {  
    private val swatch: View = row.swatch  
    private val label: TextView = row.label  
  
    init {  
        row.setOnClickListener {  
			  _ -> Toast.makeText(label.context, label.text, Toast.LENGTH_LONG).show()  
        }  
  }  
  
    fun bindTo(color: Int) {  
        label.text = label.context.getString(R.string.label_template, color)  
        swatch.setBackgroundColor(color)  
    }  
}
```
#### *Java*
```java
import android.view.View;  
import android.widget.TextView;  
import android.widget.Toast;  
  
import androidx.recyclerview.widget.RecyclerView;  
  
public class ColorViewHolderMariaa extends RecyclerView.ViewHolder {  
    private final View swatch;  
    private final TextView label;  
  
    ColorViewHolderMariaa(View row) {  
        super(row);  
  
        swatch = row.findViewById(R.id.swatch);  
        label = row.findViewById(R.id.label);  
        row.setOnClickListener(v -> Toast.makeText(label.getContext(), label.getText(), Toast.LENGTH_LONG).show());  
    }  
  
    void bindTo(Integer color) {  
        label.setText(label.getContext().getString(R.string.label_template, color));  
        swatch.setBackgroundColor(color);  
    }  
}
```
### 10.1 The Constructor
- Something outside of the ViewHolder is responsible for setting up the visual representation and providing the **View** for it to our constructor.
- Our **ColorViewHolder** is expecting this **View** to be the **`root`** of our **`row layout resource`**, so we can work with its contents.
> The job of our constructor is to find the individual widgets that we need and configure them for our use.

> The `Java code` uses **findViewById()** to access the swatch and label widgets.

> The `Kotlin code` uses **Kotlin synthetic accessors (import kotlinx.andorid.synthetic.main.row.view.\*)** to access the contents of the row and assign them to individual properties.

### 10.2 The Toast
- We also call **onClickListener()** on the row itself, to find out when it is clicked.
- There, to provide feedback to the user, we show a **Toast**.
> A Toast is a `transient message`, meaning that it displays and disappears on its own without user interaction.
> > Moreover, it does not take focus away from the currently active Activity.

    Steps to make a Toast:
1. The Toast class offers a **static makeText()** method that accepts a (1) `String` or (2) `string resource ID` and returns a `Toast instance`.
2. The makeText() method also needs the `Activity` (or other Context).
3. The makeText() method also needs `Duration`.
    - The duration is expressed in the form of the **LENGTH_SHORT** or **LENGTH_LONG** constants to indicate, on *relative basis*, how long the message should remain visible.
4. Once your Toast is configured, call its `show()` method, and the message will be displayed.

### 10.3 The Binding
- Other than needing to use the base class of **RecyclerView.ViewHolder**, there is **`no other particular protocol`** that is mandated between the *adapter* and the *view holder*.
- However, at some point, our ViewHolder needs to be handed the data that it is supposed to represent in these widgets.

> For that, ColorViewHolder has `bindTo()`.
> > It takes a color integer and pours into the label and swatch widgets.

![enter image description here](https://lh3.googleusercontent.com/owAtvgYs2EqrXbka_H-9wfsvLl_9_Wgk8PsFGHcX5z1dypHc-yIUTxuRsysITAIyjutogJYzL3F-)
- The cryptic placeholder **(%1$08x)** means that we want to format the first parameter **(%1)** as an eight-digit hexadecimal value **(08x)**.
- **setBackgroundColor()** takes a `randomly-generated color`, not a `color resource`, so we can just pass in the color integer.

### 10.4 The Adapter
- **Adapter pattern:** an adapter takes data and adapts it for some role.
  - In our case, an Adapter takes some collection of data and uses it to define the visual representation of that data, in the form of **`View`** and **`ViewGroup`** objects.

> Our Adapter - named ColorAdapter- will use the `row layout` that we defined earlier to define the visual representation of each piece of data.
> > ColorAdapter uses our `ColorViewHolder` to manage the actual widgets.

#### *Kotlin*
```kotlin
import android.view.LayoutInflater  
import android.view.ViewGroup  
import androidx.recyclerview.widget.DiffUtil  
import androidx.recyclerview.widget.ListAdapter  
  
  
class ColorAdapterMaria(private val inflater: LayoutInflater) :  
    ListAdapter<Int, ColorViewHolder>(ColorDiffer) {  
    override fun onCreateViewHolder(  
        parent: ViewGroup,  
        viewType: Int  
    ) = ColorViewHolder(inflater.inflate(R.layout.row, parent, false))  
  
    override fun onBindViewHolder(holder: ColorViewHolder, position: Int) = holder.bindTo(getItem(position))  
  
    private object ColorDiffer: DiffUtil.ItemCallback<Int> () {  
        override fun areItemsTheSame(oldColor: Int, newColor: Int)  = oldColor == newColor  
        override fun areContentsTheSame(oldColor: Int, newColor: Int) = areItemsTheSame(oldColor, newColor)  
    }  
}
```

#### 10.4.1 The Base Class
> When we created ColorViewHolder, we directly extended RecyclerView.ViewHolder.
- You can do the same thing with **RecyclerView.Adapter**, having your class (e.g., ColorAdapter) extend it directly.
- In this case, we are using **ListAdapter**, a *`supplied partial implementation`* of **RecyclerView.Adapter** that knows how to work with lists of data.

> **<u>Note 1:</u>** There are two things named ListAdapter in the Android SDK.
> > We are using `androidx.recyclerview.widget.ListAdapter`, which works with RecyclerView.\
>\
>The `android.widget.ListAdapter` interface is designed for use with the older AdapterView family of widgets, such as ListView.

> **<u> Note 2:</u>** ListAdapter uses **generics** and takes two data types:
> - The `type of data` for `individual elements` in the list to be shown (in our case, a Java Integer or Kotlin Int).
> - The `RecyclerView.ViewHolder` class that we want to use for the items in the list (in our case, ColorViewHolder).

#### 10.4.2 The Constructor and the Differ
- The ListAdapter constructor requires an implementation of a **DiffUtil.ItemCallback** object.

> Part of what ListAdapter does for us is help deal with changes to our list of data.
- This app, as it stands, only shows one set of random numbers in the list.
   - But, suppose we had a button that allowed the user to add more numbers.
- We would need our RecyclerView.Adapter to be able to show both the old numbers and the new numbers.
> ListAdapter has all the smarts to handle that for us as efficiently as possible.
> > However, ListAdapter knows nothing about our data and our visual representation of that data, and knowing more about these things helps with efficiency.\
> \
> **DiffUtil.ItemCllback** is our way of teaching **ListAdapter** more about our data.
- Specifically, a **DiffUtil.ItemCallback** has two Java methods or Kotlin functions:

|Method/ Function Name| What it Takes as Parameters |  | 
|--|--|--|
| `areItemsTheSame()`  | Takes in two pieces of data from our lists (old and changed) | If they are the `actual same thing`  | 
|`areContentsTheSame()`  | takes in two pieces of data | If their `visual representation` will be the same when the data is rendered on the screen |

- We use ColorDiffer in our ColorAdapter constructor, so now **ListAdapter** knows about how to compare our colors.


