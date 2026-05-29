# Calendar
To use the calendar widget you need to configure caldav in the configuration page.

After that the calendar will start automatically at the boot. 

Supported calendars:
- Caldav

# Music
The music widget is compatile whit all the music reprudution method in OpenHUB.

It support:
- Bluetooth
- CD
- Music Assistant *
- Subsonic API **

_* -> For Music Assistant you need to configure it in Home Assistant as a VLC telnet player. Music Assistant can't show the music that you are reproducing, but controls work_

_** -> You need to configure you self hosted instance data. Use the config page to do it_

# Weather
To use this you only need to write the name of your city in the configuration.

# Immich
To use immich widget you need two things:
- Configure it in the settings
- Create an album in immich call "OpenHUB"

OpenHUB will automatically update your photos at the end of the current slideshow.
