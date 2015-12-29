### TwitterStreamThread

Subscribes to Twitter Stream API, starts get_twitter_media - to get image from tweet, if exists. Handles exceptions.

Add last_upd on init

### InstagramHelperThread

Handles images from tweets, posted in Instagram. Get requests from redis queue:instagram.

### InstagramStreamThread

Looks through instagram locations points and saves new posted messages.
Data is being processed in get_ig_data.

Add last_upd on init

### VKCheckinsThread

Uses execute VK API method to find messages around the point.

TBD: use multiple points; rename to VKStreamThread
Add last_upd on init

### MskBeatUI

TBRemoved

### MskBeatApp

TBR

#### get_twitter_media

Relocate to TwitterStreamThread

#### exec_mysql

import from utilities

#### get_vk_data

Relocate to VKStreamThread

#### get_ig_data

Relocate to InstagramStreamThread

#### prepare_ui

delete

#### main

move to if __name__


Changing networks:
Twitter - #1
Instagram - #2
VKontakte - #3