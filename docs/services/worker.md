# Worker

## Workers([ServiceProvider](../service_provider))

<div class="location">mypygui.core.services.worker.worker.Worker</div>

### Worker.request_service

<div class="property">
    <div class="property-name">Worker.<span class="last_word">request_service</span><div class="property-type">(callback, args?, kwargs?) → None</div></div>
    <div class="property-description">
    Requests for some work to be done<br>
    Parameters:
        <ul>
            <li> <code>callback : (args?, kwargs?) → None</code><br>
            The function that will needs to be run
            <li> <code>args : tuple</code> <br>
            A tuple of arguments passed to the callback
            <li> <code>kwargs : dict</code> <br>
            A dict of arguments passed to the callback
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
