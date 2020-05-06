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