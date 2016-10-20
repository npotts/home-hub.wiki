# HomeHub

HomeHub is a home automation framework

# Components

## Brainiac

Brianiac is a database wrapper that exposes an API that can be used to register and store arbitrary data into a database. Externally, it should support JSON over HTTP, UDP, and a compiled in API

## Sensory

Sensory is a device input / output control layer

## Eventr

Eventr listens for events from sensory and brianiac and does things based off them
