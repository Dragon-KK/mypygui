# Logging

## LEVEL

<div class="location">mypygui.logging.console.LEVEL</div>

<div class="property">
    <div class="property-name"></div>
    <div class="property-description">
    An enum of the different loggging levels<br>
    The logging levels from lowest to highest are<br>
    <ul>
        <li>DEBUG
        <li>INFO
        <li>WARNING
        <li>ERROR
    </ul>
    </div>
</div>

<hr>

## Console

<div class="location">mypygui.logging.console.Console</div>

### Console.set_min_log_level

<div class="property">
    <div class="property-name">Console.<span class="last_word">set_min_log_level</span><div class="property-type">(level) → None</div></div>
    <div class="property-description">Sets the logging level</div>
</div>

### Console.set_logger

<div class="property">
    <div class="property-name">Console.<span class="last_word">set_logger</span><div class="property-type">(logger) → None</div></div>
    <div class="property-description">Provides a new logging scheme</div>
</div>

### Console.section

<div class="property">
    <div class="property-name">Console.<span class="last_word">section</span><div class="property-type">(count, char_type, kwargs?) → None</div></div>
    <div class="property-description">
        Marks a new section<br>
        Parameters:
        <ul>
            <li> <code>count : int</code><br>
            The number of characters per sectioning line
            <li> <code>char_type : str</code><br>
            The character making the sectioning line
        </ul>
    </div>
</div>

### Console.log

<div class="property">
    <div class="property-name">Console.<span class="last_word">log</span><div class="property-type">(*messages, level?, kwargs?) → None</div></div>
    <div class="property-description">
    Logs messages at a given level, kwargs are given to the logger<br>
    Parameters:
    <ul>
        <li><code>messages : [...str]</code>
        <li><code>level : [...str]</code><br>
        The logging level
    </ul>
    </div>
</div>

### Console.debug

<div class="property">
    <div class="property-name">Console.<span class="last_word">debug</span><div class="property-type">(*messages, kwargs?) → None</div></div>
    <div class="property-description">
    Logs messages at debug level, kwargs are given to the logger<br>
    Parameters:
    <ul>
        <li><code>messages : [...str]</code>
    </ul>
    </div>
</div>

### Console.info

<div class="property">
    <div class="property-name">Console.<span class="last_word">info</span><div class="property-type">(*messages, kwargs?) → None</div></div>
    <div class="property-description">
    Logs messages at info level, kwargs are given to the logger<br>
    Parameters:
    <ul>
        <li><code>messages : [...str]</code>
    </ul>
    </div>
</div>

### Console.warn

<div class="property">
    <div class="property-name">Console.<span class="last_word">warn</span><div class="property-type">(*messages, kwargs?) → None</div></div>
    <div class="property-description">
    Logs messages at warn level, kwargs are given to the logger<br>
    Parameters:
    <ul>
        <li><code>messages : [...str]</code>
    </ul>
    </div>
</div>

### Console.error

<div class="property">
    <div class="property-name">Console.<span class="last_word">error</span><div class="property-type">(*messages, kwargs?) → None</div></div>
    <div class="property-description">
    Logs messages at error level, kwargs are given to the logger<br>
    Parameters:
    <ul>
        <li><code>messages : [...str]</code>
    </ul>
    </div>
</div>

### Console.write

<div class="property">
    <div class="property-name">Console.<span class="last_word">write</span><div class="property-type">(*messages) → None</div></div>
    <div class="property-description">
    Adds to whatever was written before the last pop_written<br>
    NOTE: This is useful as other utilities in python need a logger with a write method<br>
    Parameters:
    <ul>
        <li><code>messages : [...str]</code>
    </ul>
    </div>
</div>

### Console.pop_written

<div class="property">
    <div class="property-name">Console.<span class="last_word">pop_written</span><div class="property-type">( ) → str</div></div>
    <div class="property-description">
    Returns whatever was written<br>
    NOTE: This is useful as other utilities in python need a logger with a write method<br>
    </div>
</div>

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
