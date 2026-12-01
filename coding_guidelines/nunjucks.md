# Nunjucks

## basic setup

```nunjucks
{# defaults #}
{% set component_id = "atom.text" %}
{% set tag = params.tag or "span" %}
{% set text = (params.prefix or "") ~ params.text ~ (params.suffix or "") %}

{# css #}
{% set css_base = params.css or "text--standard" %}
{% set css_modifier = params.css_modifier or "" %}

{# attributes #}
{% set id = params.id | addAttribute('id') %}
{% set css = (css_base ~ " " ~ css_modifier) | trim | addAttribute('class') %}
{% set atomic = component_id | addAttribute('data-component') %}

{% set attrs = id ~ " " ~ css ~ " " ~ atomic %}

{# MAIN CONTENT #}
<span {{attrs | safe }}>{{ text }}</span>
```

## html elements

Identify element by id and data-component and apply CSS classes.

```nunjucks
<span data-component="molecule.link" {{ id }} class="{{ css }}">
</span>
```

* Atom: `data-component="atom.text"`
* Molecule: `data-component="molecule.link"`
* Organism: `data-component="organism.example"`

## shortcuts

### addAttribute shortcut

```nunjucks
{# full attributes #}
{% set id = params.id | addAttribute('id') %}

<div {{ id | safe }}></div> {# <div id="hello"> #}
```
