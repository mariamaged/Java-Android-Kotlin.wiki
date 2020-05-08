# Android - ConstraintLayout
## 1. The Role of Containers
![enter image description here](https://lh3.googleusercontent.com/NU0FC30df21WAro1dKzHRQDINYiPt0RNOiNfMzqGZcQsTb8EvzDbrzcy1mpIIR5kV_f5j9tzA9A3)
- Here we have:
   - Three checkboxes.
   - Three labels adjacent to those checkboxes.
   - Some sort of title ("ToDo").
   - A strange "..." icon in the upper right.
   - A yellow background behind the title and icon.

> As covered previously, containers extend from **ViewGroup**, and the job of ViewGroup is to organize some number of children and display them on the screen.\
> ViewGroup extends from View, so the children of a ViewGroup can be a mix of View and ViewGroup objects.

## 1.1 Layouts and Adapter-Based Containers
- Roughly speaking, there are two major types of **ViewGroup** implementations:
    - Those that organize a set of children known at the time that your writing the app.
    - There are those that organize a set of children that cannot be known until the app is run.
> For example, if we were to write a to-do list app like the one shown above, we do not know *`how many to-do items`* there are in the *`list`*.
- That depends on how many the user enters:
   - That we save in a database.
   - A Web Service.
   - Or some other place.
> However, for each individual to-do list item, we know that the visual representation of that item is a checkbox and a label showing the task to be performed.
- So, in this case, we have both types of ViewGroup.
  - **(1)** The list of to-do items is managed by a **ViewGroup** that is `optimized` for `organizing data` at `runtime`.
  - **(2)** While each row in the list is managed by a **ViewGroup** that is `optimized` for `organizing data` when we `write the app`.

## 2. ContraintLayout: OneLayout To Rule Them All
|Container | Debut |
|--|--|
| LinearLayout | 2008 (Android 1.0) |
| RelativeLayout | 2008 (Android 1.0) |
| ConstraintLayout | 2016 |
- There is nothing that **ConstraintLayout** can do that cannot be accomplished by some mix of the classic layout classes (e.g., LinearLayout).

### 2.1 Performance
> The classic layout classes were not written with performance in mind.
- Some of their features work well but are a bit slow to execute.
- They are not not so slow as to be unusable, but they do make the app a bit more sluggish, particularly when scrolling the screen.

### 2.2 Library vs. Framework
- **`LinearLayout`**, **`RelativeLayout`**, and the other classic containers are **framework classes**.
- As a result, they could have **different implementations** on **different versions** of Android.
  - Since that causes a lot of pain for maintaining backwards compatibility, Google does not change these classes that often.\
&nbsp;
- ConstraintLayout, by contrast, comes from a library.
  - This has a cost, as now each app needs its own copy of the ConstraintLayout code.
- However, it also means that Google can keep improving ConstraintLayout, and developers can adopt newer version of the library that add new features or fix bugs.

### 2.3 ConstraintLayout
![enter image description here](https://lh3.googleusercontent.com/zfUavra4a_MfIpVcYZrNTWY6-dyKAcuOXUoBXhpjTY75lDgO96hIvkVvYzqKeCPX9WBN5GbEcmgK)

- Using widgets and containers from libraries is very similar to using widgets and containers from the framework classes, with two key differences:

#### 2.3.1 Fully-Qualified Class Name
- Widgets like **TextView** and **Button** were used as XML elements names **\<TextView>** and **\<Button>**.
- Most framework widgets work that way: the XML element can be the bare class name.\
&nbsp;
> **NO** library widgets work that way.\
> For those, the XML element needs to be the *fully-qualified* class name.
> > `<androidx.constraintlayout.widget.ConstraintLayout>`.

#### 2.3.2 app: Attributes
- You will also find that some of the XML attributes do not get the **`android:prefix`** but instead get an **`app:prefix`**.
- These are XML attributes defined by the **`library code`**, whereas android:-prefixed attributes come from **`framework code`**.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/H16e8MvyiMycdmmttOZRB6zWTlen1EUGMovmAv92GNPqAUQvZhczd91FLh1hUz3YZh0pRAtp-HnE)
> Just add `xmlns:app="http://schemas.android.com/apk/res-auto"`.

#### 2.3.3 A Quick RTL Refresher
![enter image description here](https://lh3.googleusercontent.com/MA0oB1dj3QllQ7YiD1t9m79Y5hqIN4ysLMTtwul214DJEHgVuBVPF2axPWzgtJu0JEoaIaDvhZTN)

> In general, we want the GUI to flow with the language direction. Things that you might have on the left with an LTR language usually go on the right with an RTL language, and so forth.

## 3. Simple Rows with ConstraintLayout
![enter image description here](https://lh3.googleusercontent.com/funPv4dB8Pt-IsOp7qjGWzwnUL7QyFaEisZcps1Xo9Il5S0G_7JK5YU3wF1Qv4SvNnLY8kBVwnGm)
![enter image description here](https://lh3.googleusercontent.com/ARN7Y4m0Ctn4-NZGAZr9UdwmqWVQYpMQI5_wWy9GegP6CpnbLxLm1q9QFa3OanYTAjsUOBZtFvTF)
- We give that **ConstraintLayout** a `height` and `width` of **`match_parent`**, which indicates that this widget or container should fill up the available space of its parent container.
  - In this case, the **"parent"** is a **container** that occupies most of the space on the screen, so the ConstraintLayout will fill that space.
- We also give the ConstraintLayout `padding` on all four sides, so the contents of the ConstraintLayout will be inset from the edge by however much @dimen/container_padding calls for.

> There are two XML elements that are contained in the ConstraintLayout: our TextView and our Button.
> > Both have *IDs*, *sizes*, and *captions* (via android:text).\
> However, both have `anchoring rules`, indicating `where the widgets should be positioned` within the ConstraintLayout.
>

> All attributes starting with **app:layout_constraint** are rules for children of ConstraintLayout.

    [TextView] app:layout_constraintStart_toStartOf="parent" meaning -->
1. **constraintStart:** means we are trying to constraint the `start edge` of `the widget`, where the "start" edge is on the left for left-to-right languages and on the right for right-to-left languages.
2. **toStartOf:** we are trying to anchor that edge to `start edge` of `something else`.
3. **parent:** the ConstraintLayout itself.

***

    [Button] app:layout_constraintTop_toTopOf="parent" meaning -->
- To anchor the top of the Button to the top of the ConstraintLayout.
***

    [Button] app:layout_constraintEnd_toEndOf="parent" meaning -->
- To anchor the "end" of the Button to the "end" of the ConstraintLayout.
***

    [TextView] app:layout_constraintBaseline_toBaselineOf="@id/button"
- Here, "baseline" refers to the invisible link that appears to "sit" upon.
- Here, we are anchoring the baseline of the TextView to the baseline of the Button, so wherever the Button winds up, the TextView will have a matching **`vertical position`**.
> A **TextView** - and, any *`subclasses`*, like **Button** - has a baseline.

***

    [Button] app:layout_constraintStart_toEndOf="@id/label"
- This says that we want to anchor the start edge of the Button to the end edge of the TextView.
- The Button has an unusual `android:layout_width` value: 0dp.
   - As a result, the Button will be *stretched* to fill the space between the two anchor positions.
- If instead the width were `wrap_content`, the Button width would be determined by its caption, and it would be ***centered*** in between those two anchor positions.

