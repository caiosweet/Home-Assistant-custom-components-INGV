# INGV Earthquakes

<p class='img'>
  <img src='https://github.com/caiosweet/Home-Assistant-custom-components-INGV/blob/main/assets/brand/logo_128.png'/>
</p>

[![hacs][hacsbadge]][hacs] [![Validate](https://github.com/caiosweet/Home-Assistant-custom-components-INGV/actions/workflows/validate.yaml/badge.svg)](https://github.com/caiosweet/Home-Assistant-custom-components-INGV/actions/workflows/validate.yaml)

[![GitHub latest release]][githubrelease] ![GitHub Release Date] [![Maintenancebadge]][Maintenance] [![GitHub issuesbadge]][GitHub issues]

[![Websitebadge]][website] [![Forum][forumbadge]][forum] [![telegrambadge]][telegram] [![facebookbadge]][facebook]

[![Don't buy me a coffee](https://img.shields.io/static/v1.svg?label=Don't%20buy%20me%20a%20coffee&message=🔔&color=black&logo=buy%20me%20a%20coffee&logoColor=white&labelColor=6f4e37)](https://paypal.me/hassiohelp)

Instructions on how to integrate the INGV Earthquakes feed into Home Assistant.

All credit goes to Malte Franken [@exxamalte](https://github.com/exxamalte).

The `ingv_centro_nazionale_terremoti` integration lets you use a QuakeML feed provided by the
Italian [Istituto Nazionale di Geofisica e Vulcanologia](http://www.ingv.it/it/) with information
about seismic events like earthquakes on the Italian Peninsula.
It retrieves incidents from a feed and shows information about those
incidents filtered by distance to Home Assistant's location.

Entities are generated, updated and removed automatically with each update
from the feed. Each entity defines latitude and longitude and will be shown
on the default map automatically, or on a map card by defining the source
`ingv_centro_nazionale_terremoti`. The distance in kilometers is available as the state
of each entity.

<p class='img'>
  <img src='https://github.com/caiosweet/Home-Assistant-custom-components-INGV/blob/main/assets/images/map.png' />
</p>

The data is updated every 5 minutes and retrieves all events from the last 24 hours by default.

<div class='note'>

The material used by this integration is provided under the [Creative Commons Attribution 4.0 International](http://creativecommons.org/licenses/by/4.0/).
It has only been modified for the purpose of presenting the material in Home Assistant.
Please refer to the [creator's disclaimer notice](http://terremoti.ingv.it/en/webservices_and_software) and [Terms of service](http://www.fdsn.org/webservices/) for more information.

We acknowledge the INGV and ISIDe Working Group of the National Earthquake Observatory project and its sponsors, including the Italian Presidenza del Consiglio dei Ministri, Dipartimento della Protezione Civile, for providing data/images used in this integration.

</div>

## How to install

1. Install via [HACS](https://hacs.xyz/), or copy the entire **ingv_centro_nazionale_terremoti** folder into the **custom_components** folder in your root directory.
   You will need to create the **custom_components** directory if this is your first custom component.
2. Restart Home Assistant.

## Configuration

### Config flow user interface

To configure this integration go to: `Configurations` -> `Integrations` -> `ADD INTEGRATIONS` button, search for `INGV` and configure the component.

You can also use the following [My Home Assistant](http://my.home-assistant.io/) link

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=ingv_centro_nazionale_terremoti)

### YAML configuration

1. Add the following lines to your `configuration.yaml`:

   ```yaml
    # Example configuration.yaml entry
    ingv_centro_nazionale_terremoti:
        location: "Home"
   ```

2. Save it.
3. Restart Home Assistant.

> NOTE:
> In an environment other than HassOS, you will probably need to install the dependencies manually.
> Activate the Python environment Home Assistant is running in and use the following command:
>
> `python3 -m pip install aio_quakeml_ingv_centro_nazionale_terremoti_client`

### CONFIGURATION VARIABLES

| Variables          | Type        | Requirement   | Default   |  Description |
|--------------------|-------------|---------------|------------|--------------|
|**location**| string | optional | Location name defined in your `configuration.yaml` | Location name.
|**latitude**| string | optional | Latitude defined in your `configuration.yaml` | Latitude of the coordinates around which events are considered.
|**longitude**| string | optional | Longitude defined in your `configuration.yaml` | Longitude of the coordinates around which events are considered.
|**radius**| float | optional | 50.0 | The distance in kilometers around Home Assistant's coordinates in which seismic events are included.
|**minimum_magnitude**| float | optional | 3.0 | The minimum magnitude of an earthquake to be included.
|**scan_interval**| int | optional | 300 | The time in seconds for each update.
|**start_time**| int | optional | 24 | The start-time delta in hours. (e.g., last 18 hours)

## State Attributes

The following state attributes are available for each entity in addition to the standard ones:

| Attribute          | Description |
|--------------------|-------------|
| latitude           | Latitude of the earthquake. |
| longitude          | Longitude of the earthquake. |
| source             | `ingv_centro_nazionale_terremoti` to be used in conjunction with `geo_location` automation trigger. |
| region             | Textual description of named geographic region near to the event. |
| magnitude          | Reported magnitude of the earthquake. |
| depth              | The depth of the quake in km. |
| status             | The Evaluation Status of the quake (preliminary, confirmed, reviewed, final, rejected). |
| mode               | The Evaluation Mode of the quake (manual or automatic). |
| publication_date   | Date and time when this event occurred. |
| event_id           | Returns the short id used in the feed to identify the earthquake in the feed. |
| image_url          | URL for a map not provided in the feed that marks the location of the event. This could for example be used in notifications. **Images are only available for magnitude >= 3**. |

![geo_location](https://github.com/caiosweet/Home-Assistant-custom-components-INGV/blob/main/assets/images/geo_location.png)

## Sensor

This integration automatically creates a sensor that shows how many entities
are currently managed by this integration. In addition to that the sensor has
some useful attributes that indicate the freshness of the data retrieved
from the feed.

| Attribute              | Description |
|------------------------|-------------|
| status                 | Status of last update from the feed ("OK" or "ERROR").  |
| last update            | Timestamp of the last update from the feed.  |
| last update successful | Timestamp of the last successful update from the feed.  |
| last timestamp         | Timestamp of the latest entry from the feed.  |
| created                | Number of entities that were created during last update (optional).  |
| updated                | Number of entities that were updated during last update (optional).  |
| removed                | Number of entities that were removed during last update (optional).  |

![sensor](https://github.com/caiosweet/Home-Assistant-custom-components-INGV/blob/main/assets/images/sensor.png)

## Full Configuration

```yaml
# Example configuration.yaml entry
ingv_centro_nazionale_terremoti:
  location: "Home"
  latitude: 41.89
  longitude: 12.51
  radius: 100
  minimum_magnitude: 2.0
  scan_interval: 300
  start_time: 24

```

## Example Zone

```yaml
zone:
  - name: geoalert
    latitude: !secret latitude_home
    longitude: !secret longitude_home
    radius: 100000 # The radius of the zone in meters
    passive: true
```

## Example Automation

```yaml
automation:
  alias: INGV Quakes Notification Send
  description: ''
  trigger:
    - platform: geo_location
      source: ingv_centro_nazionale_terremoti
      zone: zone.geoalert
      event: enter
  condition: []
  action:
    - service: notify.discord
      data:
        title: New INGV Quakes
        message: |
          Rilevato terremoto a una distanza di {{trigger.to_state.state}} Km da
          casa. Magnitudo: {{trigger.to_state.attributes.magnitude}}  Epicentro:
          {{trigger.to_state.attributes.region}} Profondità:
          {{trigger.to_state.attributes.depth}} km. {% set data_utc =
          trigger.to_state.attributes.publication_date %}
          {{as_timestamp(data_utc)|timestamp_custom('%H:%M:%S - %d/%m/%Y')}}
  mode: queued
```

## Example Lovelace Map Card

```yaml
type: map
entities:
  - entity: person.YOUR_PERSON
geo_location_sources:
  - ingv_centro_nazionale_terremoti
dark_mode: true
default_zoom: 8
aspect_ratio: '16:9'
hours_to_show: 72
```

___

## [Other information](https://hassiohelp.eu/2019/10/06/home-assistant-package-eventi-naturali/)

## [My Package](https://github.com/caiosweet/Package-Natural-Events/tree/main/config/packages)

```yaml
type: markdown
title: ''
content: >-
  {% set ingv_entities = integration_entities("ingv_centro_nazionale_terremoti") %}
  {% set latest = namespace(entity_id=false, time=none) %}
  {% for event in expand(ingv_entities) | selectattr('domain', 'eq', 'geo_location') %}
    {% if event.state not in ['unknown', 'unavailable'] %}
      {% set ts = as_timestamp(event.attributes.get('publication_date'), none) %}
      {% if ts is not none and (latest.time is none or ts > latest.time) %}
        {% set latest.entity_id = event.entity_id %}
        {% set latest.time = ts %}
      {% endif %}
    {% endif %}
  {% endfor %}
  {% set entityid = latest.entity_id %}

  {# START ->> if geo_location entities exist #}
  {% if entityid %} 
  {% set alert_type = {0:'info', 1:'success', 2:'warning', 3:'warning', 4:'error'} %}
  {% set code = {0:'White', 1:'Green', 2:'Gold', 3:'Orange', 4:'Red'} %} 
  {% set url = "https://shakemap.ingv.it/data/{}/current/products/{}.jpg" %}
  {% set viewurl = "https://shakemap.ingv.it/#event/{}" %} 
  {% set openmap = "https://www.openstreetmap.org/?mlat={}&mlon={}#map=12/{}/{}" %}
  {% set id = state_attr(entityid, 'event_id') %} 
  {% set magnitudo = state_attr(entityid, 'magnitude')|float(default=0) %} 
  {% set lat = state_attr(entityid, 'latitude') %} 
  {% set long = state_attr(entityid, 'longitude') %} 
  {% set utc = as_timestamp(state_attr(entityid, 'publication_date'),0) %} 
  {% set depth = state_attr(entityid, 'depth')|default(none) %}
  {# MACRO MAGNITUDE LEVEL #}
  {% macro mag(m) -%}
    {% if 0 <= m < 2 %}0{% elif 2 <= m < 3 %}1{% elif 3 <= m < 4 %}2
    {% elif 4 <= m < 6 %}3{% else %}4{% endif %}
  {% endmacro %}
  {% set level = mag(magnitudo)|int(0) %}
  {% set alert = alert_type[level] %}
  {% set color = code[level] %}
  {# MACRO BOLD TEXT FORMAT and COLOR according to the warning LEVEL #}
  {%- macro form(data) -%}
    <font color="{{color}}">**{{data}}**</font>
  {%- endmacro -%}
  ___

  <ha-alert title="TERREMOTO 
  {{ utc|timestamp_custom('%H:%M:%S del %d-%m-%Y') 
  if utc is not none else 0 }}" alert-type={{alert}}>


  Un terremoto di magnitudo {{ form(magnitudo) }}
  è avvenuto nella zona: 
  [{{ state_attr(entityid, 'region') }}]({{ openmap.format(lat,long,lat,long) }})
  a {{ form(states(entityid)) }} km da casa,
  con coordinate epicentrali {{ lat }}, {{ long }},
  ad una profondità di {{ form(depth) }} Km.


  {# PERSON #}
  {% set state_dict = {'home': 'casa', 'not_home': 'fuori casa', 'unknown': '❓'} %} 
  {% for person in expand(states.person) %} 
  {% if 'latitude' in person.attributes and person.attributes.latitude is not none %} 
  {% set distanza = distance(lat|default(0), long|default(0), person.entity_id|default(0)) %}
  {{ "📍 {} ({}) a circa {} km dall'epicentro.".format(
    person.name|upper, state_dict.get(person.state, person.state), distanza|round(1, default=0)
    ) }} 
  {% else %}
  {{ "📍 {} ({})".format(person.name|upper, state_dict.get(person.state, person.state)) }} 
  {% endif %} 
  {% endfor %}

  [INGV](http://terremoti.ingv.it/) [Hai Sentito Il Terremoto?](http://www.haisentitoilterremoto.it/) 


  </ha-alert>

  {# IMAGE AND LINK #}
  {% if magnitudo >= 3 %}

  [Intensity]({{url.format(id,'intensity')}}) ~ 
  [PGA]({{url.format(id,'pga')}}) ~ [PGV]({{url.format(id,'pgv')}}) ~ 
  [PSA0]({{url.format(id,'psa0p3')}}) ~ [PSA1]({{url.format(id,'psa1p0')}}) ~ 
  [HSIT](http://eventi.haisentitoilterremoto.it/{{id}}/{{id}}_mcs.jpg)


  {% if is_state('binary_sensor.download_file', 'on') %}

  <a href="{{ viewurl.format(id) }}"><img
  src="/local/hassiohelp/downloads/lastquake.jpg?t='{{now().timestamp()}}'"></a>
  {% else %} 
  <a  href="{{ viewurl.format(id) }}"><img
  src="{{ url.format(id, 'pga') }}"></a>
  {% endif %} {% endif %}


  {# SENSOR STATUS #}
  {% else %}
  
  {% for entity in ingv_entities %}
  <ha-alert title="{{ state_attr(entity, 'friendly_name') }}" alert-type="info">
  {{ state_attr(entity, 'status')|slugify(separator=" ") }} - {{ states(entity) }}
  </ha-alert>
  {% endfor %}
  {% endif %}

```

![Markdown Card](https://github.com/caiosweet/Home-Assistant-custom-components-INGV/blob/main/assets/images/ingv-terremoti-feed-image-url.png)

## Trademark Legal Notices

All product names, trademarks and registered trademarks in the images in this repository, are property of their respective owners. All images in this repository are used by the author for identification purposes only. The use of these names, trademarks and brands appearing in these image files, do not imply endorsement.

[hacs]: https://github.com/hacs/integration
[hacsbadge]: https://img.shields.io/badge/HACS-Default-orange.svg

[GitHub latest release]: https://img.shields.io/github/v/release/caiosweet/Home-Assistant-custom-components-INGV
[githubrelease]: https://github.com/caiosweet/Home-Assistant-custom-components-INGV/releases
[GitHub Release Date]: https://img.shields.io/github/release-date/caiosweet/Home-Assistant-custom-components-INGV

[Maintenancebadge]: https://img.shields.io/badge/Maintained%3F-Yes-brightgreen.svg
[Maintenance]: https://github.com/caiosweet/Home-Assistant-custom-components-INGV/graphs/commit-activity
[GitHub issuesbadge]: https://img.shields.io/github/issues/caiosweet/Home-Assistant-custom-components-INGV
[GitHub issues]: https://github.com/caiosweet/Home-Assistant-custom-components-INGV/issues

[website]: https://hassiohelp.eu/
[Websitebadge]: https://img.shields.io/website?down_message=Offline&label=HassioHelp&logoColor=blue&up_message=Online&url=https%3A%2F%2Fhassiohelp.eu

[telegram]: https://t.me/HassioHelp
[telegrambadge]: https://img.shields.io/badge/Chat-Telegram-blue?logo=Telegram

[facebook]: https://www.facebook.com/groups/2062381507393179/
[facebookbadge]: https://img.shields.io/badge/Group-Facebook-blue?logo=Facebook

[forum]: https://forum.hassiohelp.eu/
[forumbadge]: https://img.shields.io/badge/HassioHelp-Forum-blue?logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAGXRFWHRTb2Z0d2FyZQBBZG9iZSBJbWFnZVJlYWR5ccllPAAAA0ppVFh0WE1MOmNvbS5hZG9iZS54bXAAAAAAADw/eHBhY2tldCBiZWdpbj0i77u/IiBpZD0iVzVNME1wQ2VoaUh6cmVTek5UY3prYzlkIj8%2BIDx4OnhtcG1ldGEgeG1sbnM6eD0iYWRvYmU6bnM6bWV0YS8iIHg6eG1wdGs9IkFkb2JlIFhNUCBDb3JlIDUuNS1jMDIxIDc5LjE1NTc3MiwgMjAxNC8wMS8xMy0xOTo0NDowMCAgICAgICAgIj4gPHJkZjpSREYgeG1sbnM6cmRmPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5LzAyLzIyLXJkZi1zeW50YXgtbnMjIj4gPHJkZjpEZXNjcmlwdGlvbiByZGY6YWJvdXQ9IiIgeG1sbnM6eG1wTU09Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC9tbS8iIHhtbG5zOnN0UmVmPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvc1R5cGUvUmVzb3VyY2VSZWYjIiB4bWxuczp4bXA9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC8iIHhtcE1NOkRvY3VtZW50SUQ9InhtcC5kaWQ6ODcxMjY2QzY5RUIzMTFFQUEwREVGQzE4OTI4Njk5NDkiIHhtcE1NOkluc3RhbmNlSUQ9InhtcC5paWQ6ODcxMjY2QzU5RUIzMTFFQUEwREVGQzE4OTI4Njk5NDkiIHhtcDpDcmVhdG9yVG9vbD0iQWRvYmUgUGhvdG9zaG9wIENDIDIwMTQgKFdpbmRvd3MpIj4gPHhtcE1NOkRlcml2ZWRGcm9tIHN0UmVmOmluc3RhbmNlSUQ9ImFkb2JlOmRvY2lkOnBob3Rvc2hvcDo0MWVhZDAwNC05ZWFmLTExZWEtOGY3ZS1mNzQ3Zjc1MjgyNGIiIHN0UmVmOmRvY3VtZW50SUQ9ImFkb2JlOmRvY2lkOnBob3Rvc2hvcDo0MWVhZDAwNC05ZWFmLTExZWEtOGY3ZS1mNzQ3Zjc1MjgyNGIiLz4gPC9yZGY6RGVzY3JpcHRpb24%2BIDwvcmRmOlJERj4gPC94OnhtcG1ldGE%2BIDw/eHBhY2tldCBlbmQ9InIiPz4xQPr3AAADq0lEQVR42rRVW2wMURj%2Bz5lL7V27KG26KIuUEJemdalu3VN3Ei/ipSWUuIV4FB4kHrwo8VLRROJBgkYElZCi4olG4rVoROOSbTa0u7pzO/6Z2Zmd3Z2uevBn/8zsf/7zff/tnKGMMRi/pjM6/j08oKiqCm1tbTA4OAhuoqkS8KKPVjceOcgJngkfnl%2B5JiWH0pQvcfUPhULQ0dEBPp8PDBZZlqGyshLGFKG0fHHr/QfNlxnbjFp7uOcl8VVVj%2BXu9XohkUgY2NRpdJMpc5qWN5971zu7ftsWkSAX2iKLYg3NZ/t6Kxbu2Oi2x4g8IxSKSDR2tLXh2JOn3nAkKv9GAzPtyigS%2BSdV1B3sejhv09lTxTBcCXjRK9buu96%2BZG/7dUYEryK59EXWewNcza7zl%2Br237kpessC4yIITIlGGk88666OtR6VMFKmZhZY9sGsdw1ATgFU1O7et%2Brki56JVUtqsl4kl0CVUjB57vo1Tad7X4Wj9U1S0vRj8HfRSQKVC5auPN7zctqiPTs1Rz2pBV6xcOuq%2BkOPusVAeZWxDg5wl%2Bhz1vW%2BpBFMDIYXt9y%2BF6lr2a6kR7IEmipDeFYsRkVewFcTyAXcBtNMhTxCTTErUxZdu96qLW8varhFsyrnQCQOYNXU8qBp//4TH/jkHZ3UCTXFoncQGKciP1SiN1JDVY2IJwgEjq3jYMVsZgC/HSBw9RnA8CgBjmS3MkdefE638sCV0WGQk9/QXYNRicH%2B7eWwYUGpOT4oq%2Bfq0Upw4SEPVOCLnwOWp5o%2BgskfWEoZe8Qg6CGwcp7XWFVxTc0UYdlMrLmQsP8zVuQcWFNiORFCTSvRQTWQs6W101SRXE7/xiDSBeC5BKywRLx/KqbuA44TYUQS4HHfsLHEcZyhulP32zjEUwL2ACuPt24%2BR0HhnONJBA8IoRlG/4P4/%2B57FTTyC9bUMAQk8OJ9Am69VsHjC2cOJbPaU0iQn4DxrjnSwVwp4eF2XwC63uBVLCchpXgQPAiUUrM8xBwlfeqs%2Bc7JwFn//KHKtAI8IkVejFgIgY8p2etEB7cPDbF32wSE8pwx926XTx6pAcPxxmFlzIo2o/qPy84sb4JTSMb7v3qiGFhJIaAzw1wbkmh8tu4IrqKm4v347V1qmvQGKvjJjEyf7v/pX3GmrGp%2BtT73UDyRHCPLMBDKwUj801dl4P7Fwc8fh0rLwiaBrp2dN2Do%2Bxfb%2Bd%2BE2GwEe%2BEPTYaW1gNQUiKaBP9T/ggwAJik5dEKYSC3AAAAAElFTkSuQmCC
