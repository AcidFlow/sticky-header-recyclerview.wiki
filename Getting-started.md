# Installation

# How do I use it?

## Basic Usage

Create your `RecyclerView` and `LayoutManager` the usual way.

In the layout containing your RecyclerView, place a ViewGroup aligned with the top of your RecyclerView.

```xml
<FrameLayout>
    <android.support.v7.widget.RecyclerView />
    <!-- This layout is here to receive the sticky header -->
    <FrameLayout /> 
</FrameLayout>
```

Your adapter will be in charge of rendering every element and header in the `RecyclerView`.
Create your adapter and make it implements the  `IHeaderProvider` interface. 
You will probably end up calling `onCreateViewHolder( parent, YOUR_HEADER_VIEWTYPE )` and  `onBindViewHolder(YourHeaderViewHolder vh, position)` respectively in `onCreateHeaderViewHolder()` and `onBindHeaderViewHolder()`.

If you are *not* using a `GridLayoutManager` you just need to add the `StickyHeaderItemDecoration` to your `RecyclerView` and you are ready.

```java
RecyclerView rv = ( RecyclerView ) findViewById( R.id.recyclerView );
ViewGroup sticky = ( ViewGroup ) findViewById( R.id.sticky );
rv.addItemDecoration( 
    new StickyHeaderItemDecoration( manager, headerProvider, sticky) 
);
```

If your header view is not fully opaque, you have to provide the background color of the `Canvas` on which your  `RecyclerView` is drawn.

```java
RecyclerView rv = ( RecyclerView ) findViewById( R.id.recyclerView );
ViewGroup sticky = ( ViewGroup ) findViewById( R.id.sticky );
rv.addItemDecoration( 
    new StickyHeaderItemDecoration( manager, headerProvider, sticky, 
        getResources().getColor( R.color.your_color ) 
    ) 
);
```

If you use a `GridLayoutManager` you need to set the `SpanSizeLookup`
```java
gridLayoutManager.setSpanSizeLookup(
    new StickyHeaderSpanSizeLookup( 
       new DefaultHeaderSpanSizeProvider( gridLayoutManager, headerProvider )       
    )
);
```