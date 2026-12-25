# Rendering

## Composite

<div class="location">mypygui.core.services.Composites.Composite.Composite</div>

### Composite.canvas

<div class="property">
    <div class="property-name">Composite.<span class="last_word">canvas</span><div class="property-type">tkinter.Canvas</div></div>
    <div class="property-description">
    The canvas associated with the composite
    </div>
</div>

### Composite.composited_element

<div class="property">
    <div class="property-name">Composite.<span class="last_word">composited_element</span><div class="property-type">RenderNode __link__</div></div>
    <div class="property-description">
    The render node for which the composite is made
    </div>
</div>

### Composite.scroll_y

<div class="property">
    <div class="property-name">Composite.<span class="last_word">scroll_y</span><div class="property-type">(amount) → None</div></div>
    <div class="property-description">
    Scrolls in the y direction<br>
    Parameters
    <ul>
        <li> <code>amount : int</code><br>
        The amount by which the composite should be scrolled
    </ul>
    </div>
</div>

### Composite.scroll_x

<div class="property">
    <div class="property-name">Composite.<span class="last_word">scroll_x</span><div class="property-type">(amount) → None</div></div>
    <div class="property-description">
    Scrolls in the x direction<br>
    Parameters
    <ul>
        <li> <code>amount : int</code><br>
        The amount by which the composite should be scrolled
    </ul>
    </div>
    Returns:
</div>

<hr>

## TODO

<hr>

<style>
    .last_word{
        color : orangered !important;
    }
    .property-description{
        font-size:1.2em;
    }
    h2{
        font-size: 2em;
        margin: 0 !important;
        color : white;
        background-color : #444;
        padding: 0.3em;
        margin-top: 1em;
        border-left: solid 10px grey;
    }
    h3{
        visibility:hidden;
        height:0;
        margin:0;
    }
    .location{
        color : white;
        background-color : #444;
        padding: 0.5em 2em;
        font-size: 1em;
        font-family: monospace;
        border-left: solid 10px grey;
    }
    .property-name{
        font-family: monospace !important;
        color: darkcyan;
        margin: 1em 0 0 0;
        font-weight : bold;
        font-size: 1.5em;
    }
    .property-type::before{
        content: ' : ';
    }
    .property-type{
        display: inline;
        font-size:0.75em;
        color:yellowgreen;
    }
    li{
        padding-left:1rem;
    }
    .property{
        margin-left:1em;
        padding-left:0.5em;
        border-left:10px solid black;
    }
</style>
