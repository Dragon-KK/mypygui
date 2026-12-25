# Events

## Event

<div class="location">mypygui.core.services.events.event.Event</div>

### Event.Types

<div class="property">
    <div class="property-name">Event.<span class="last_word">Types</span><div class="property-type">Enum (static)</div></div>
    <div class="property-description">
    Currently supported dom events are
    <ul>
        <li>click
        <li>mouse_up
        <li>enter
        <li>key_press
        <li>key_release
        <li>leave
        <li>mouse_over
        <li>resize
        <li>hover_start
        <li>hover_end
        <li>scroll
    </ul>
    </div>
</div>

### Event.type

<div class="property">
    <div class="property-name">Event.<span class="last_word">type</span><div class="property-type"><a href="#eventtype">Event.Type</a></div></div>
    <div class="property-description">
    The type of the event
    </div>
</div>

### Event.propogate

<div class="property">
    <div class="property-name">Event.<span class="last_word">propogate</span><div class="property-type">bool</div></div>
    <div class="property-description">
    Set to false to stop the event from propogating
    </div>
</div>

### Event.opposite_direction

<div class="property">
    <div class="property-name">Event.<span class="last_word">opposite_direction</span><div class="property-type">bool</div></div>
    <div class="property-description">
    Set to True to propogate the event from parent to child (instead of child to parent)
    </div>
</div>

### Event.target

<div class="property">
    <div class="property-name">Event.<span class="last_word">target</span><div class="property-type">DOMNode __link__</div></div>
    <div class="property-description">
    The target of the event (the one who emitted it usually)
    </div>
</div>

### Event.info

<div class="property">
    <div class="property-name">Event.<span class="last_word">info</span><div class="property-type">Object __link__</div></div>
    <div class="property-description">
    An object containing information about the event
    </div>
</div>

<hr>

## EventEmitter

<div class="location">mypygui.core.services.events.event_emitter.EventEmitter</div>

### EventEmitter.target

<div class="property">
    <div class="property-name">EventEmitter.<span class="last_word">target</span><div class="property-type">DOMNode __link__</div></div>
    <div class="property-description">
    The target of the event emitter (the one who emits the events)
    </div>
</div>

### EventEmitter.event_handler

<div class="property">
    <div class="property-name">EventEmitter.<span class="last_word">event_handler</span><div class="property-type"><a href="#eventhandlerserviceprovider">EventHandler</a></div></div>
    <div class="property-description">
    Reference to the event_handler (in order to emit events)
    </div>
</div>

### EventEmitter.never_propogate

<div class="property">
    <div class="property-name">EventEmitter.<span class="last_word">never_propogate</span><div class="property-type">bool</div></div>
    <div class="property-description">
    Set to True in order to never propogate events that are in the normal direction
    </div>
</div>

### EventEmitter.disabled

<div class="property">
    <div class="property-name">EventEmitter.<span class="last_word">disabled</span><div class="property-type">bool</div></div>
    <div class="property-description">
    Set to True in order to stop emitting events
    </div>
</div>

### EventEmitter.subscribers

<div class="property">
    <div class="property-name">EventEmitter.<span class="last_word">subscribers</span><div class="property-type">dict[<a href="#eventtypes">Event.Types</a>, Tuple[fn, bool]]</div></div>
    <div class="property-description">
    Stores the callback (fn) and whether events emitted by children notified too (bool)
    </div>
</div>

### EventEmitter.subscribe

<div class="property">
    <div class="property-name">EventEmitter.<span class="last_word">subscribe</span><div class="property-type">(event_type, callback, notify_child_events?) → None</div></div>
    <div class="property-description">
        Subscribe to the events of a particular type<br>
        Parameters:
        <ul>
            <li> <code>event_type : <a href="#eventtypes">Event.Types</a></code> <br>
            The type of the event to subcribe to
            <li> <code>callback : (event) → None</code><br>
            The function that should be called when the event is emitted
            <li> <code>notify_child_events : bool</code><br>
            Set to True in order to get notified by events emitted by children also
        </ul>
    </div>
</div>

### EventEmitter.dispatch

<div class="property">
    <div class="property-name">EventEmitter.<span class="last_word">dispatch</span><div class="property-type">(event) → None</div></div>
    <div class="property-description">
        Dispatches an event (by requesting it to the event_handler using <code><a href="#eventhandlerrequest_dispatch">EventEmitter.request_dispatch</a></code>)<br>
        Parameters:
        <ul>
            <li> <code>event : <a href="#event">Event</a></code> <br>
            The event
        </ul>
    </div>
</div>

### EventEmitter.emit

<div class="property">
    <div class="property-name">EventEmitter.<span class="last_word">emit</span><div class="property-type">(event) → None</div></div>
    <div class="property-description">
        Emits the event to all that subscribed to it<br>
        Parameters:
        <ul>
            <li> <code>event : <a href="#event">Event</a></code> <br>
            The event
        </ul>
    </div>
</div>

### EventEmitter.propogate

<div class="property">
    <div class="property-name">EventEmitter.<span class="last_word">propogate</span><div class="property-type">(event) → None</div></div>
    <div class="property-description">
        Propogates the event to parent event emitter (or to children if opposite direction is set to true on the event)<br>
        Parameters:
        <ul>
            <li> <code>event : <a href="#event">Event</a></code> <br>
            The event
        </ul>
    </div>
</div>

### EventEmitter._dispatch

<div class="property">
    <div class="property-name">EventEmitter.<span class="last_word">_dispatch</span><div class="property-type">(event) → None</div></div>
    <div class="property-description">
        Dispatches an event (by calling <code><a href="#eventemitteremit">EventEmitter.emit</a></code> and <code><a href="#eventemitterpropogate">EventEmitter.propogate</a></code>)<br>
        Parameters:
        <ul>
            <li> <code>event : <a href="#event">Event</a></code> <br>
            The event
        </ul>
    </div>
</div>

<hr>

## EventHandler([ServiceProvider](../service_provider))

<div class="location">mypygui.core.services.events.event_handler.EventHandler</div>

### EventHandler.request_dispatch

<div class="property">
    <div class="property-name">EventHandler.<span class="last_word">request_dispatch</span><div class="property-type">(event_emitter, event) → None</div></div>
    <div class="property-description">
    Requests for an event to be dispatched<br>
    Parameters:
        <ul>
            <li> <code>event_emitter : <a href="#eventemitter">EventEmitter</a></code> <br>
            The event emitter that requested dispatch
            <li> <code>event : <a href="#event">Event</a></code> <br>
            The event
        </ul>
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
