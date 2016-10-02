FAQs - Both Anticipated and Actual
----------------------------------
### General

#### Converting from old versions of IO Docs spec to new

* See [this gist in Python](https://gist.github.com/hskrasek/7469f2c5d0650fc58bd1)
* And [converted to Javascript](https://gist.github.com/MikeRalphson/94c973c17f1d21720c86fb74a5186e8e)
* [Old version of README.md](https://github.com/MikeRalphson/iodocs/blob/oldschema/README.md) containing spec. description

* See also [for WADL conversion](https://github.com/jeremiak/wadl-to-iodocs/blob/master/wadl_to_iodocs.py)

#### Auto-generated IO Docs schema

* IO Docs specification schema (pre-Summer 2014) - see /schemas directory
* IO Docs specification schema (post-Summer 2014) - see /schemas directory

### Updating web dependencies

* jQuery - any jQuery v1.x.x should work without issue
* jQueryUi - create a custom build containing core, widgets, mouse, button, **tabs**, slider, datepicker, effects (core), effect: slide
* style.css now contains a few changes. It should probably be compiled from style.scss with something like [node-sass](https://github.com/sass/node-sass), but it depends on the now-deprecated [compass](https://github.com/Compass/compass). So work is ongoing to replace that dependency
* Alpaca forms - you're on your own at the moment

### Configuration

### Features