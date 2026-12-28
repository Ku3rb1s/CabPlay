# Changelog

English · [Deutsch](CHANGELOG.de.md)

All versions of CabPlay (up to 1.12: ETS2 CarPlay). Get the current version from [Releases](../../releases/latest).

## 1.25.0 (2026-12-28)

- **Search for destinations in CabPlay**: the maps app now has "Search" – cities, companies, fuel stations, rest stops, workshops and dealers, plus favorites and recent destinations. Before you start, you see up to three routes with travel time, distance and roads and pick one; the game's own navigation then guides you along it. With a job, the place is added as a stop and your job destination stays. In the style of Apple Maps or Google Maps, depending on your setting.
- **Six new languages**: French, Spanish, Brazilian Portuguese, Czech, Hungarian and Russian – interface, voice guidance, on-screen keyboard and the menu in the game. Fixed voice commands now also work in French and Spanish if the speech pack is installed in Windows. No native speaker has checked the new translations yet – please report wrong or clumsy texts as an issue. Polish and Turkish have been revised.
- **New wallpapers**: "Layers" in eight colours, each in light and dark.
- **Reworked apps**: Vehicle, Job, Logbook, Speed cameras, Weather and CabPlay Ultra are clearer, with text and colours that are easier to read in light and dark. Glass edges glow less, and apps open out of their icon.
- **Route line in the right lane**: on simple roads the blue line now runs on your side of the road instead of the middle – on the left in the UK. Junctions and wide US highways are drawn cleanly.
- **Correct road numbers**: fuel stations and rest stops show the number of the road they are really on. If none can be assigned reliably, none is shown.
- **Road Trip**: CabPlay now recognises cars from the game files, including RAM and Dodge. Display shape and parking camera are not adapted for these two yet – if you own the DLC, an issue with your `cabplay.log` helps.
- **Crash with TMRealWalk fixed**: together with other plugins that hook into the game's picture, the game could crash shortly after the start (issue #20).
- **CabPlay Ultra**: the short freeze when opening the app for the first time is gone.
- **Smaller fixes**: page dots no longer appear twice or on top of the arrival bar, the back button also closes Report and Sound, and map buttons can be reached with steering wheel buttons. Log files are entirely in English.

## 1.24.2 (2026-12-12)

- **Reverse gear in the instrument cluster**: in the top-down view while reversing, the upper half of the ground was missing – road and terrain faded to black in the middle of the picture. Now the ground is even everywhere.
- **Tidier Dashboard**: the tiles are exactly as tall as the sidebar again. The dots at the bottom fade out after three seconds on the Dashboard and the widget page and come back with every touch; on the app pages they stay. With the Apple map style, the speed limit sits right at the top right.
- **Liquid Glass**: the glass surfaces have a subtle shading in their curve and look more three-dimensional.
- **Tablet and accessory displays more robust**: several safeguards in the plugin, among others when changing trucks and when removing the tablet. If another plugin that also drives the navigation display is loaded (e.g. WestPlay), the log shows a note (issue #17).

## 1.24.1 (2026-12-07)

- **YTHQ tablet shows CabPlay**: with a tablet installed (YTHQ Tablet/GPS and similar), the tablet and the navigation display stayed black – the tablet drew over CabPlay's picture. Now both show CabPlay. Other accessory displays such as camera mirrors keep working as before (issue #17, #19).
- **Format that fits the tablet**: CabPlay detects the tablet by itself and draws the picture in its format. The tablet and the truck display share one picture – under Settings › Display & brightness › Display in the truck › "Tablet picture" you choose which one should fit exactly. If you remove the tablet, the truck display's format applies again after a few seconds.

## 1.24.0 (2026-12-04)

- **Page dots like CarPlay**: all dots at the bottom are now round dots of the same size – including the widget page and Dashboard – with the same size and spacing as real CarPlay. On the widget page and Dashboard they stay visible all the time and sit in the same place as on the Home screen.
- **Navigation screen in ATS**: the plugin now reloads the screen while still in the menu, as soon as the game has finished loading – so that, for example, the YTHQ tablet no longer stays black (issue #17).
- **Routes over mod roads**: if CabPlay doesn't know part of the route (roads from mods), the remaining distance now includes that part. Before the gap there is no false "arrival" and no turn announcement across the gap.
- **Names from mods**: mods with umlauts or Chinese characters in their name are now found. If reading very large mods hangs, CabPlay takes a break instead of trying again and again.
- **Phone remote**: if an antivirus briefly locks the file with the code, your phones stay connected. Releasing outside the area and cancelled touches are handled correctly.
- **Lots of fixes**: compass with "North up", signposts of an old route, switching between two foreign languages, sorting in Sports, lyrics, "Reset positions" in all map styles, assistance in standby, swallowed taps after swiping, the Now Playing widget, website icons in the browser, 3D buildings and map tiles.

## 1.23.2 (2026-11-29)

- **No more crash with YouTube in the browser**: with the ad blocker on, CabPlay could crash after a few seconds on YouTube. The ad blocker's scripts now go into the page in a targeted, safe way.
- **Names from mods more reliable**: while you drive, CabPlay regularly checks whether your mods have changed – even if the game only reports the mod list after you pick a profile. Changed files in unpacked mods are detected, and very large game logs no longer slow it down.
- **Fixes**: the "Back" and "More …" buttons in the map menu no longer jump away when tapped. Glass buttons swell the same in the PC window as in the truck. "Reset positions" also resets the arrival card and compass.

## 1.23.1 (2026-11-28)

- **No more hangs with large mods**: CabPlay now reads company and city names from your mods in the background. With large mods the window used to show "Not responding" for minutes – even after every settings change. Mods are now only read again when they change, and much faster.
- **Apple Maps**: in full screen a compass with the heading (N, NE, E …) at the top right while the buttons are hidden. All surfaces on the map – buttons, arrival, turn banner, sheets, map menu – now share the sidebar's glass. In 3D view the location arrow lies on the road like a disc.
- **3D buildings**: rounded corners, lighter roofs and softly shaded walls – like Apple Maps.
- **Liquid Glass**: the light rim shines in the diagonal corners with a fine colour fringe; switches and sliders split the light slightly at the edge. Glass buttons swell on tap depending on their size. App icons have real glass layers lit from above.
- **Fixes**: with the app bar on the right, the map fills the whole screen again. The X in the "Sound" and "Report" sheets no longer jumps on tap. "Customize Icons" is centred. A custom position for the arrival card is now kept.
- **Chinese**: updated translation by KloseY.

## 1.23.0 (2026-11-26)

- **Widget page like CarPlay**: to the left of the Dashboard there is now a page of widgets – clock, date, weather, forecast, sunrise and sunset, Now Playing, levels, notifications, My Teams and more. Two or three stacks side by side, swipe up or down within a stack. Set it up under Settings › Widgets.
- **Apple Maps like in the car**: the speed limit sits at the top right, and the buttons only appear after a tap on the map – route overview, sound (sound on, alerts only, sound off), report, pan with arrows and "Done", plus + and −. New location arrow, larger arrival display, and no empty display without a route.
- **Icons**: the navigation and music icons no longer go together – the music icon follows the app playing on the PC (Spotify or Apple Music). "Customize Icons" with Standard, Dark and Clear like Apple, clearer app icons, page dots and settings in CarPlay style.
- **Type with the PC keyboard**: in CabPlay text fields in the truck – browser, search, settings – you can now type directly with your PC keyboard. Can be switched off in the in-game menu under "PC keyboard in CabPlay".
- **Browser**: in the address bar, a tap places the cursor, holding shows a magnifier, plus "Paste" and "Select All". The keyboard is solid and rounded like iOS, and a tap on the page closes it.
- **Easier setup**: if the game isn't in your Steam library, just choose the game folder yourself – the plugin is installed right away. Settings are clearer, with widgets in their own row.
- **Crash with NVIDIA features**: with NVIDIA Smooth Motion and similar layers, the plugin now looks for the game's picture in a separate helper process – the game itself is no longer touched for this.
- **Safer and more reliable**: the Spotify sign-in is stored encrypted, the phone remote code can be renewed, the truck screen and the PC window no longer overwrite each other's settings when saving, and updates no longer overwrite anything while CabPlay is still running.
- **Lots of fixes**: weather in °F and correct weekdays in the US, instrument cluster with UK units, fines and tolls after restarting the game, kilometres after switching trucks, speed camera tone in traffic jams, Steam folders with umlauts, Spotify after an expired sign-in and more.

## 1.22.1 (2026-11-24)

- **Chinese with Pinyin**: the on-screen keyboard now types Chinese like on the iPhone – enter pinyin, then tap the character in the bar above the keys (the space bar takes the first suggestion). For Simplified and Traditional Chinese, dictionary by KloseY. Plus more Chinese place names.
- **Crash with NVIDIA features fixed**: with NVIDIA Smooth Motion, game filters or graphics mods like Snowy Moon, the game crashed when changing graphics settings or the window size. CabPlay now finds the game's picture behind such layers too.
- **Calls on the PC**: when you answer a call in the CabPlay window on your PC, you now hear the caller too – before, only the text appeared there.
- **Faster Assist app**: the road scene follows the "Map frame rate" and draws together with the map. At 15 or 20 frames it needs only about half the CPU time, and a bit less at 30 too.
- **Frame rate 20 is right**: the "20" setting only delivered 15 frames per second so far – now it really is 20.

## 1.22.0 (2026-11-22)

- **New "Browser" app**: web pages right on the display in your truck, built like Safari – a start page with favorites, recently visited sites and a privacy report, up to five tabs with an overview, private browsing, and videos including live streams. While driving it can play sound only, if you like.
- **Ad and pop-up blocker**: the browser blocks ads, trackers and many cookie banners with Ghostery's filter lists. Windows a page opens without your tap are blocked – with "Open" in case you do want them.
- **Works like Safari**: tap the address to see it selected (ⓧ clears it), swipe from the edge to go back or forward, press and hold a link for a menu (Open, Open in New Tab, Copy Link), press and hold Back for the history and press and hold Tabs for a new or private tab and closing.
- **On-screen keyboard in four languages**: English, German, Polish and Turkish with a globe key, special characters by pressing and holding, word suggestions above the keys, careful auto-correction, auto-capitalization and a double space for a period. All under Settings › General › Keyboard; learned words stay on your PC.
- **In the design of iOS 27**: Liquid Glass with real light refraction at the edges, a light rim on icons, and a glass lens that glides to the selection in every bar – which you can also drag with your finger. Settings with a header bar, search as a capsule at the bottom and larger switches; a "Tint" slider for the glass.
- **New icons** for Assist, Browser, CabPlay Ultra, Vehicle, Notifications and Dashboard; Music, Radio and Speed cameras are easier to read in the light design.
- **Settings search** now finds the right entries in English, Polish, Turkish and Chinese too – before, only German words worked.
- **Faster**: installations from before October 17 still had GPU transfer switched off – CabPlay then ran without the graphics card and needed about twice the CPU time. This update switches it on once (Settings › General › Plugin & game).
- **Leaner map building**: building the map needs much less memory, waits when memory is low and tries again after a memory error – especially for ATS with many DLCs.

## 1.21.0 (2026-11-21)

- **New "Assist" app**: the map on the left, the driver assist view from the instrument cluster on the right – the road with its lanes, your route as a blue band, traffic around you, traffic lights and signs. Tap it to show only the scene, with the turn banner and arrival on top. The gear opens the driver assist settings directly; background and settings are the same as in the instrument cluster.
- **Sites in the driver assist view**: fuel stations, company yards, rest areas, ports and quarries now show up as ground – your truck no longer stands in the dark when you drive in.
- **Lights at night**: oncoming vehicles have headlights, and with low beam a warm light cone falls in front of your own truck (further with high beam).
- **Calmer picture**: vehicles fade in smoothly at the edge of the visible range instead of popping up, distant roads fade out towards the horizon, and the blue band shows a subtle shimmer while driving. In the light design, vehicles stand out more clearly.
- **Smoother**: new map sections are built in smaller steps – fewer short stutters in the driver assist view.
- **ATS**: on- and off-ramps have the yellow left edge like in the game.
- **ATS map**: without the Oregon and Washington DLCs the map could be built, but the map check failed and the old map stayed. Fixed.

## 1.20.2 (2026-11-20)

- **Menus at high resolutions**: the menu (Ctrl+F8) and the touch window now scale with your resolution – no longer tiny in 1440p and 4K, with sharp text. You can also pick the size yourself: Ctrl+F8 › Start & display › Menu size.
- **Large second display**: the touch window (Ctrl+Alt+M) can now just show CabPlay – handy for trucks with a small navigation screen. The mouse stays with the game so you can keep looking around; use the window while the menu is open. Turn it on under Ctrl+F8 › Touch › Window display only.
- **Map elements per map style**: every map style remembers the positions of the turn banner, speed display and so on – after switching styles they are back where you set them for that style.
- **Truck marker size**: Settings › Maps › Truck symbol: Small, Medium or Large.
- **CabPlay Ultra**: starting the engine no longer shows the "low oil pressure" warning every time while the pressure is still building up.
- **ATS map**: if some state DLCs are missing, building the map no longer fails – the map then shows the states you own.
- **Stability**: CabPlay no longer creates a helper swap chain at startup. This affected systems where the game crashed when changing graphics settings or on Alt+Tab.

## 1.20.1 (2026-11-18)

- **With OptiScaler**: the game no longer crashes while loading when OptiScaler (also together with other graphics mods) is in the game folder.
- **Graphics settings and Alt+Tab**: CabPlay no longer interferes when the game re-creates its back buffer – this mainly affected systems with the NVIDIA driver in fullscreen.
- **Quitting with other plugins**: when other plugins run alongside (e.g. BeyondCab), the game no longer crashes on exit.
- **Navigation in buses**: after loading, the display shows CabPlay right away instead of the old game navigation – before, only after shifting into reverse once.
- **Traditional Chinese**: if no Taiwan voice is installed, a Hong Kong voice (e.g. Tracy) now reads the announcements instead of the Simplified Chinese voice – just as the settings show.

## 1.20.0 (2026-11-17)

- **Natural Chinese voice**: Chinese announcements can now be read by the AI voice Xiaoyu (Kokoro) – right in the app, without internet. Download it under Settings › Voice assistant as soon as announcements are set to Chinese. Place and road names are converted to Chinese for it; three more voices are available.
- **Choose the announcement language**: navigation, dispatcher, speed cameras and announcements can use a different language than the interface. The language list also shows each language in yours, e.g. "Chinese, Simplified (简体中文)".
- **Calmer lane guidance**: on-ramps and acceleration lanes no longer appear as an extra lane. The lanes of an exit appear about 300 m ahead and stay, and before roundabouts every lane shows the roundabout symbol with its exit.
- **Indicator camera**: after switching to the outside view and back, the picture no longer freezes.
- **Instrument cluster**: clock and temperature move aside when many warning lights are on. The display key now also switches to the "Job" design. In driver assist the turn banner over the road is easier to read.
- **With graphics mods**: with a `dxgi.dll` in the game folder (e.g. TAA/DLSS mods or ReShade) CabPlay now also finds the navigation display, and the game no longer crashes when changing graphics settings.
- **Bus lines**: the English announcement at the final stop sounds friendlier, and before the last stop the bus line widget stays centred.
- **Tidied up**: the old voice Kerstin is removed – CabPlay deletes her files itself, Olivia takes her place. Notes without a map no longer show a file path but the way to the setting.

## 1.19.0 (2026-11-16)

- **Settings tidied up the Apple way**: every setting now has exactly one place. There are new pages for the mirror camera, the display in the truck, and gauges and driver assist in the instrument cluster. Under General › Reset you can reset single areas or everything. Notes are shorter, and all volume sliders move in steps of 1.
- **New cluster design "Job"**: round gauges left and right, in between the job with route, cargo, distance left, delivery time, pay and progress – in a bus the bus line with next stop, delay and passengers.
- **Arrange the Google and Apple map styles**: the turn banner and the speed display can now be placed in a corner there – the look stays like the original. A button resets all positions.
- **Bus lines**: the Job app shows the stops more clearly, with arrows for boarding and alighting passengers. "Next stop" only comes once the bus pulls away, and navigation announcements no longer cut off a stop announcement.
- **More accurate navigation**: with two turns close together the arrow shows the right one, wrong lane arrows from the previous junction are gone, and the next speed limit only uses signs on your own route.
- **Map**: the island under the A16 bridge in Rotterdam and the A12 interchange near Antwerp are now land instead of water.
- **Indicator camera with mods**: if a truck has camera mirrors from a mod, you can turn on the indicator camera for it under Settings › Mirror camera.
- **Fixes**: CabPlay starts with the game even when it's set to run as administrator. With reduced texture quality the navigation display no longer stays black. In the Scania with Smartdash the coloured border around the display is gone. Without access to Wikimedia no broken logo appears, and AI voices download via a mirror when Hugging Face is blocked.

## 1.18.8 (2026-11-15)

- **Long song titles like Apple CarPlay**: if a title doesn't fit, it sits left-aligned, scrolls smoothly to its end after a short pause, waits there and then starts again – on the navigation screen and in CabPlay Ultra. Artist and album simply end with "…". In the instrument cluster a long title no longer runs over the gauges, and the scrolling no longer jitters.
- **Indicator camera in the MAN Lion's Coach and Iveco S-Way**: both draw the divider between the mirrors in grey or brownish grey instead of black – CabPlay now recognises it and shows the camera when you indicate, even under a grey sky.
- **No more wrong indicator camera**: vehicles without camera mirrors in the game – such as all Scania, the Mercedes Actros or older Volvo and DAF trucks – sometimes showed an image with the map when indicating. The indicator camera is now only available in vehicles that really have camera mirrors in the game.
- **Driver assist in CabPlay Ultra**: in ATS, no red stop bar appears under your own truck any more once it is already in the junction, and the light's remaining time sits next to the light instead of above your own lane. The distance to the vehicle ahead is measured from your own front, so it is correct in a bus too. In the UK, the speed limit sign hint appears on the left edge.
- **Traffic lights on the navigation screen**: in the UK the navigation shows the light for your own carriageway instead of the oncoming one. In ATS it no longer shows the light of oncoming or crossing traffic at junctions where the route turns.
- **More stable and secure**: a rare game crash when the image size changes (e.g. switching to a truck with a different display format) is fixed. A settings file edited by hand no longer resets all settings – if it is really broken, a backup is kept. Phone control now only accepts connections from your home network, and the app log keeps going in long sessions.

## 1.18.7 (2026-11-15)

- **Job app and widget for bus lines**: when you drive a line with the bus DLC, the job widget shows the next stop like the driver display in a real bus, with the timetable, the deviation ("+3 min" / "on time") and the stop after that; at the stop it shows the departure with time left and how many passengers get on and off. The job app shows the whole line as a timeline, plus passengers on board, punctuality and the distance to the next stop. The instrument cluster shows the next stop as a widget too – only the deviation is coloured, orange from 5 minutes late.
- **Stop announcements with 3D sound**: if you like (Settings › Navigation & alerts, only in a bus), CabPlay announces "Next stop" and "We are arriving at …" with a chime – it sounds from a speaker at the back of the bus and stays there when you turn your head in the interior camera. The volume has its own setting, with "Test bus announcement" to listen to it.
- **Volume sliders**: in Sounds & volume and in the map menu you now set volumes with sliders in steps of 5, by tapping or dragging – touch in the game included. The chime is quieter, and announcements are set quieter by default.
- **App bar at the top or bottom**: the app bar can now also sit at the top or the bottom (Settings › Home screen & app icons › Sidebar). Map, music and backgrounds run underneath the bar.
- **Ingame menu in HDR**: if you play with HDR, the ingame menu (Ctrl+F8) now shows at the right brightness instead of washed out or glaring. The HDR menu setting can be changed in the menu if needed.
- **United Kingdom**: in the UK the next speed limit shows mph like the signs, and the lane hints in the instrument cluster use left-hand traffic – also after motorways and slip roads.
- **Calmer lane hints**: at rest areas and exits you don't take, the lane hint no longer jumps back and forth. Exits with two exit lanes are now shown correctly too.
- **Chinese announcements with a Chinese voice**: with the interface in Chinese and a Chinese Windows voice installed, it reads the announcements again – without spelling them out. Turns, delivery deadline, breaks, speed cameras, weather and phone are fully translated in every language. Thanks to KloseY, YaYu-87 and yzget for the reports!
- **Check engine light in CabPlay Ultra**: once the engine has 10 % damage or more, the yellow check engine light comes on in the instrument cluster – time for the workshop.
- **More improvements**: if the app doesn't start with the game the first time, the plugin tries up to three times. The plugin now writes its log to `cabplay.log` next to the DLL. With Google and Apple Maps, the turn instruction, arrival time and speed display can be hidden again. The live ticker now also shows national team matches (Nations League, friendlies).

## 1.18.6 (2026-11-14)

- **CabPlay recognises the cab**: some trucks come with different interiors. CabPlay now reads from the game which one is installed and adjusts the navigation image to match. In the Scania R/S 2016 it fills the large display with Smartdash and sits in the visible strip with the standard interior. The same goes for the Renault T (2019 / 2024) and the Freightliner Cascadia (gauges / digital). Touch hits the right spot in both cases.
- **Widgets in CabPlay Ultra** (Settings › Instrument cluster › Widgets): between the speedometer and the rev counter, a small card like in CarPlay Ultra shows break, delivery deadline, range and consumption in turn. If something gets tight, it jumps to the front and lights up orange or red. You can choose which widgets appear and whether they switch.
- **CabPlay Ultra closer to Apple**: the speedometer now shows the range with a fuel arc at the bottom, and the rev counter shows coolant, AdBlue or air pressure as you choose. Music alone in the centre stands free with a large cover; the Music design adds progress and remaining time. On a coloured background the gauges sit on a dark glass disc. The trip computer is a clean list, and the Bars design shows two bars per side with the driver-assist road scene in the centre.
- **Map, music and next speed limit**: like CarPlay Ultra, the Map and Music designs now have a glass bar at the bottom with speed, limit and gear. The map shows the turn instruction at the top left; Music shows the title and artist large with a thick progress bar and the cover on the right. The next speed limit appears in every design, in grey and small next to the current sign, with the distance.
- **New gauges and bottom bar**: the new "Classic" (light ring with scale) and "Sporty" (red) styles. If you like, the bottom bar shows only the odometer, with time and temperature moving to the top (Settings › Instrument cluster › Bar style). If the range is already shown in the speedometer or the bar, the bottom bar no longer repeats it.
- **New CabPlay Ultra app**: you can now adjust the instrument cluster right on the navigation screen, like on Apple. Next to the live preview you pick the design, background, colour, centre and gauges and switch widgets, start-up animation, notifications and the bottom bar with a tap. Every choice applies at once, and tapping the preview moves to the next design. When switching designs, speed, gear, limit and navigation glide to their new place, the background dims softly at night, and if you like, navigation notifications slide into the top of the cluster as a card (Settings › Instrument cluster › Notification cards).
- **New backgrounds and a smoother start**: waves, aurora and starry sky are new backgrounds for CabPlay Ultra, all in the background colour you choose. When switching on, the logo fades in softly, the needles sweep up, hold briefly and then glide straight to the real speed while navigation and music already slide in.
- **CabPlay Ultra without guesswork**: in the Scania R/S 2016, Renault T and Cascadia, CabPlay now knows whether the instrument cluster is digital. With a digital display CabPlay Ultra is fully available; with gauges it stays off instead of ending up on the small display between them.
- **Traditional Chinese (繁體中文)**: the interface with place and club names, the ingame menu (Ctrl+F8), the update window and the file dialogs are now also available in Traditional Chinese with Hong Kong wording – translated once again by KloseY, thank you! If Windows is set to Chinese for Taiwan, Hong Kong or Macau, CabPlay picks it automatically. In Simplified Chinese, the update window, file dialogs and bus notices are newly translated.
- **Reversing camera in buses, English announcements for Chinese**: in the three buses (MAN Lion's Coach, Volvo 9700, Scania Touring), the navigation screen shows the reversing camera across the whole display when you reverse, just like in the game. As in the original, the camera stays on after manoeuvring until you go faster than 15 km/h; this also applies to the F-150 and Bronco (ingame menu › Game's reversing camera). With the interface in Chinese, voice announcements now come in English instead of an English voice reading out the Chinese text.

## 1.18.5 (2026-11-13)

- **Navigation image fits 20 more trucks on its own**: in many older trucks the cab display only shows part of the navigation image. CabPlay now calculates the visible area from the game's cab models, among others for the DAF XF, Iveco Stralis and Hi-Way, MAN TGX, Mercedes Actros 2014, Scania S 2024e and Volvo FH (2012). In ATS this also covers Kenworth, Peterbilt, Mack, International, Volvo VNL and Western Star. Your own settings still take priority. Thanks to yzget!
- **Chinese automatically**: with "Automatic (like Windows)", CabPlay now appears in Chinese on a Chinese Windows instead of English. Thanks to 782553362!
- **Sea west of Iceland**: west of the Westfjords and off Reykjavík, a slanted land edge ran through the sea on the map. It is water everywhere there now. CabPlay rebuilds the map once for this.
- **CabPlay Ultra in the MAN TGX 2020**: the bottom bar with temperature, range and AdBlue was hidden by the display frame. Like in the Lion's Coach, it now sits higher, and the turn signal arrows and the ends of the bar move away from the slanted corners.
- **Indicators in the display** (Settings › Instrument cluster): automatic, on or off. Automatic follows the original display. The MAN TGX, Lion's Coach, DAF, Iveco S-Way, Kenworth T680, Volvo VNL and Ford Bronco have real indicator lights next to the display, so the arrows in CabPlay Ultra stay off there.
- **Fixed**: in the touch window (Ctrl+Alt+M), clicks landed too low in trucks with a set visible area (e.g. the Scania R). Also, the Scania R/S 2016 no longer gets a preset area: with Smartdash, the image otherwise sat as a strip at the top of the large display.
- **In-game menu**: at the dealer and in the main menu, "Game data" now shows a gray "Not available right now" instead of a red "Doesn't match the game version".

## 1.18.4 (2026-11-12)

- **Sea around Iceland**: Iceland now has a real coastline with open sea around it on the map. Before, everything around it was land, with only rectangular bits of water along the coast. CabPlay rebuilds the map once for this.
- **Mirror camera in buses**: when you indicate, CabPlay now also shows the camera mirrors in the Volvo 9700 and the MAN Lion's Coach. Before, the game's map or nothing at all sometimes appeared there.
- **CabPlay Ultra in buses**: the instrument cluster can now be switched on in the Volvo 9700 and the MAN Lion's Coach as well. In the Lion's Coach, the turn signal arrows and the bottom bar move away from the rounded corners of the display.
- **Visible area in the instrument cluster** (Settings › Instrument cluster): if something is cut off at the edge in a vehicle, you can set the margin at the top, bottom, left and right per vehicle.
- **Song titles in the instrument cluster**: long titles pause briefly and then scroll smoothly to the left like in CarPlay, without jumping back.
- **Fixed**: an automatic map rebuild could break off when a second CabPlay instance started at the same time. If something goes wrong, the log is now kept as `map-update-failed.log`.

## 1.18.3 (2026-11-12)

- **Bus DLC (Coaches)**: CabPlay recognises the MAN Lion's Coach, Scania Touring and Volvo 9700 as buses. The navigation image fits the Lion's Coach display, the blinker camera uses the camera mirrors of the Volvo 9700 and Lion's Coach (the Touring only has glass mirrors), and the instrument cluster shows the bus at its real length.
- **Bus line in the job app**: all stops with timetable times, boarding and leaving passengers and how many are on board. Reached stops and the next one show "on time" or "+N min" like in the game.
- **Intermediate stops in the navigation**: the arrival shows the time and distance to the next stop ("Arrival Osnabrück"), the stops appear as numbered dots along the route, and shortly before a stop the turn card announces "Stop · Osnabrück".
- **Display format per truck** (Settings › Display & brightness): for older trucks like the Scania R or MAN TGX you can choose the format of the cab display and set the visible area, so nothing is stretched or cut off. The area is already set for the Scania R and Streamline. There is also a new "Small" text size. Thanks to yzget for the report!
- **Fixed**: lane guidance no longer shows too many arrows at junctions, the next speed limit no longer appears too early, touch (Ctrl+Alt+M and directly in the cab) also hits the right spot in trucks with a cut-off display and in buses, and in the classic map the arrival no longer sits under the speedometer.
- Also: the automatic map rebuild after game updates and new DLCs is more reliable and keeps its log when something goes wrong.

## 1.18.2 (2026-11-11)

- **Fixed**: with the "Apple Maps" map style, an empty turn card showing only "Then" appeared at the top without a route – it is hidden again while no route is active.
- **Fixed**: in Chinese, the zoom button "Auto" is now correctly "自动" (automatic) instead of "汽车" (car).

## 1.18.1 (2026-11-11)

- **Next speed limit in the navigation**: like Mercedes MBUX, the upcoming limit appears small next to the current sign, with the distance – or as a bar below it (Settings › Navigation & Hints). In ATS as a US sign. Idea by KloseY, thanks!
- **Apple Maps style like in CarPlay**: lane arrows at the top of the turn card with small dividers, turn arrow on a grey junction (only with the roads that really exist), speed limit sign at the top right, compass with the heading (can be switched off), arrival at the bottom left and a glass navigation card on the dashboard.
- **More Chinese**: KloseY's new translation with city, place and sign names (Iceland too), club names in sports and Chinese units. Song titles, licence plates and vehicle names stay as they are. The in-game menu (Ctrl+F8) is now available in Chinese as well.
- **More accurate map**: at motorway interchanges and junctions the map no longer draws false bridges over the road (reported by KloseY near Felixstowe). CabPlay rebuilds the map once for this.
- **Fixed**: traffic lights for the opposite direction no longer show as yours, the blue lane no longer ends up on the opposite side after junctions, three-digit speed limits fit into the sign, and the map menu sits cleanly next to the app bar.
- Also: logs and error reports to GitHub are now in English so everyone can read them.

## 1.18.0 (2026-11-10)

- **Chinese (Simplified)**: CabPlay is now also available in 简体中文 – navigation, instrument cluster, settings and announcement texts. The translation is by KloseY, many thanks! Choose it under Settings › General › Language; with Windows set to Chinese it is picked automatically.
- **Tesla-style driver assistance**: vehicles in your planned path turn blue (can be switched off with "Highlight vehicle ahead in blue"), parked vehicles at the roadside now appear too, and the path gets stronger when accelerating and fainter when braking. The road looks calmer, and at a red light a wide red bar marks the stop line.
- **Buildings turn see-through** when they hide your path – for example at a turn in town.
- **Apple-style transitions**: designs blend softly into each other, turn instructions, music and warnings slide in, and in reverse the gauges move aside to make room for the reversing aid.
- **More accurate blind spot warning**: it only warns about vehicles going your way, not oncoming traffic, and only the vehicle turns red.
- **Fixed**: the mirror camera in the instrument cluster no longer shows a wrong image at times, the traffic light no longer disappears while waiting, the stop line sits at the light, vehicles close behind each other no longer overlap, and the turn arrow has the right size again.
- Also: the calendar shows the date in your language, and the steering angle for the reversing aid no longer causes error messages in the game log.

## 1.17.0 (2026-11-09)

- **Reversing aid**: in reverse gear, driver assistance shows where your rear end is going – curved by your steering angle, calculated with the real dimensions of truck and trailer. Plus the trailer angle with a jackknife warning. If a vehicle is in the way, the lines end there and the distance is shown. Also without a trailer.
- **Blind spot warning and speed limit ahead**: if you indicate while someone is driving next to you, the adjacent lane turns red. Below the speed limit you see the next limit with its distance, and your trailer articulates on screen just like in the game.
- **More accurate blue lane**: it now follows the real lanes of the map, runs through junctions and turns and stays on the lane even when you stand next to it.
- **More Apple style in the instrument cluster**: cruise control as a dot on the speedometer, shift indicator with manual gearbox, gauges thin, thick or with a needle, more colours including "Multicolour", Apple-style indicators and, if you like, "hello" in handwriting at start-up.
- **New backgrounds**: solid colour, gradient, mountains and contour lines in a background colour of your choice, or the navigation wallpaper, softly blurred. In the settings with preview tiles and colour circles.
- **CabPlay window while playing**: while the game is running, the CabPlay window is relieved so nothing stutters. You can quit CabPlay at any time from the icon in the notification area.
- Also: long labels in the service design are no longer cut off, the end of the rev counter ring is clean, and the bar design shows the red zone fixed on the track.

## 1.16.0 (2026-11-08)

- **CabPlay Ultra in the instrument cluster (beta)**: CabPlay can now also take over the digital instrument cluster behind the steering wheel – with eight designs from dials and music with large cover art to the map. Switch it on in the CabPlay menu in the game under "Instrument cluster · Beta", the display key (I by default) cycles through the designs.
- **Driver assistance**: the road ahead from your game's map – with lanes, junctions, elevation and bridges – and the traffic around you as cars, vans, trucks and buses with brake lights. The blue lane shows your route, adaptive cruise control marks the vehicle ahead, plus traffic lights with countdown, speed limits and roadworks. In ATS with yellow lines and US signs, also for the Road Trip cars.
- **More accurate map**: roads as wide as in the game (narrow country roads narrower), junctions in their real shape, smooth curves and slopes, plus town streets that are missing from the game map but can be driven. The map rebuilds once after the update.
- **No more frozen screen**: with the mirror camera or picture in picture the app could freeze after a while – this is fixed.
- **Mirror camera**: it only looks for the dividing line where the game files say it is and no longer mistakes signs for it. At night the image is no longer upside down.
- **Logbook**: single trips can be deleted. If you load an older save, CabPlay asks whether later trips should be removed.
- Also: long song titles scroll in the app too, lanes on the navigation map are on the right side again when the lane count differs, and the ATS map build no longer fails its check.

## 1.15.1 (2026-11-04)

- **Map building is visible**: if the map is still being built after you quit the game, CabPlay shows this in the Windows notification area – with a message, progress in the tooltip and "Quit now".
- **Fewer crashes**: broken requests to the phone remote or the Spotify sign-in and a full disk during an update no longer crash the app.
- **Logbook**: the current trip stays up to date in the list, and free drives with a truck change are no longer lost.
- **Settings**: loading and resetting now apply fully, for example to the language of the in-game menu. Changing settings no longer sends the wallpapers along, and your own images may have spaces in their names.
- **Spotify and radio**: the Spotify sign-in is no longer lost when several requests run at once. Radio stations without title info no longer keep a second connection open.
- **Update info**: "New in …" now appears in full and in English. Old update packages are removed.
- Also: the editor shows the route and connection again after a map build or game switch, radio stations and lane learning data survive a crash while saving, and the app is called CabPlay in Windows notifications and Task Manager.

## 1.15.0 (2026-11-03)

- **Mirror camera when indicating**: in trucks with camera mirrors, the display shows that side's wide-angle mirror when you indicate – like a blind spot camera, undistorted in 16:9. If a video is playing as picture in picture, the camera can take its place. Options under Settings › Video: wide angle or main mirror, 20, 30 or 60 frames per second, indicator arrow in the picture. Works in the Volvo FH, DAF 2021/XD/XF Electric, Iveco S-Way and Renault T, in ATS in the Volvo VNL, Kenworth T680 and Freightliner Cascadia; untested in the MAN TGX.
- **Video as picture in picture**: switch to another app and the video keeps playing small in a corner. Drag it to another corner, three sizes, the buttons appear when you hover over it. On the dashboard, the music widget then shows the video with its buttons.
- **Better Video app**: a timeline to tap and drag, seeking by holding (faster and faster), speed from 0.75× to 2×, videos continue where you left off and pause during calls.
- **TikTok** – including short links from the TikTok app. If you like, **other websites** with a built-in player too (Settings › Video, off by default): tapping the video acts as a click in the page, pop-ups are blocked. Also new there: "Clear history" and "Clear cookies".
- **Logbook with map** (Settings › Apps › Logbook, off by default): every trip with its route – from, to, cargo, distance, pay, tolls and fines, profit and a mini map –, distance per country and all your driven routes as a purple layer on the map. Stored only on your PC.
- **Map updates after game updates now finish**: they took longer than a short drive and started over on every launch. The app now finishes the map after you quit the game (at most 10 minutes).
- The phone remote speaks the app's language, so do the video players. Plus many fixes and more complete translations (English, Polish, Turkish).

## 1.14.10 (2026-10-31)

- **Many more rivers and lakes on the map**: many waters were missing or cut off so far – for example the Rhine at the bridge near Duisburg. The game draws them with older water materials that the map did not recognise as water. The app now reads all water materials straight from the game data. In ETS2 this puts more than twice as much of the game's water on the map (e.g. the Rhine at Cologne, the Garonne, Loire and Douro, the Albufera near Valencia), in ATS about three times as much (e.g. the Columbia River, the Missouri at Great Falls, the Spokane River, the Rio Grande).
- **Cleaner shores and towns**: roads and houses at water level are no longer drawn in the water (quays, piers, shore roads), and towns above one of the game's water planes – such as Málaga, Villa San Giovanni or Newport (ATS) – stand on solid ground.
- **Map updates with fewer DLCs**: if you don't own all map DLCs, you previously never got your own up-to-date map – the check compared it with the bundled map of all DLCs and took the smaller map for broken. The check now recognises missing DLCs.
- For this, the map is rebuilt once in the background after the update (a few minutes; your current map stays until then).

## 1.14.9 (2026-10-31)

- **Wrong direction after loading**: if you drove the wrong way on the motorway after starting the game, the navigation showed "Follow the route" and the distance kept growing instead of following the new route. The app had matched the truck to the route's way back on the opposite carriageway. Now, while driving, only route parts in your driving direction count – the navigation shows the game's new route with the next place to turn around.

## 1.14.8 (2026-10-30)

- **Reversing camera on ETS2/ATS 1.62**: when CabPlay had to reload the navigation texture (see 1.14.7), the display of the Road Trip cars no longer switched to the parking camera when reversing. Fixed – the camera shows up as usual again.

## 1.14.7 (2026-10-30)

- **ETS2 1.62 (beta)**: the in-cab navigation screen sometimes showed only the red "GPS" placeholder instead of CabPlay. ETS2 1.62 sometimes loads the navigation texture at game start, before the plugin is running. CabPlay now detects this and has the game reload the texture shortly after you get in – after about 2 seconds, CabPlay is on the screen. Thanks to KamsatoAyaka for the detailed report (#2).

## 1.14.6 (2026-10-29)

- **Reversing camera of the Road Trip cars**: in the Ford F-150 2023 and the Ford Bronco 2024 (ATS), the navigation screen shows the game's parking camera again when reversing – with guide lines and 360° view. As soon as you drive forward, CabPlay is back. In trucks, CabPlay stays on screen when reversing. Can be turned off in the in-game menu (Ctrl+F8) under "Game's reversing camera".

## 1.14.5 (2026-10-27)

- **Map updates without a running game**: if you start the app without a game (e.g. after an update), it rebuilds outdated maps of all installed games in the background – the ATS map is ready before you start ATS. If you start a game meanwhile, the build for the other game stops (so nothing stutters) and is done later. Your current map is never touched.
- **Settings › Map data** shows both games with status and date, each with a "Rebuild map now" button.
- **Long jobs**: the route in the navigation now reaches about 3,000 km (it used to end after roughly 650 km). Long routes are calculated about ten times faster – the interface no longer freezes and the map stays smooth.
- **More stable**: three possible game crashes fixed in the plugin (image transfer, empty vehicle data); in touch mode, keyboard and wheel can no longer be blocked by mistake. Settings, hotkeys and the Spotify login are no longer lost if something crashes while saving; a damaged config or places file no longer stops the app from starting or the map from loading.

## 1.14.4 (2026-10-26)

- **More accurate turns**: no more "U-turn" or "sharp turn" in the middle of loop ramps, no turn announced for a mere bend of the road next to a junction, no double announcements for the same exit. If the game's AI signals to the other side than a short wiggle of the lane, the signal wins.
- **Ferries**: its own "Take the ferry" announcement with a ship icon instead of wrong turns at the pier.
- **Direction from signposts**: signs for the opposite direction no longer count (it said e.g. "towards München" instead of "towards Nürnberg"). In ATS, sign words such as MAXIMUM, EXIT, SOUTH and signs on company sites are no longer destinations, nor are state names and clearance heights.
- **Lane guidance**: a turn lane that only appears shortly before an exit is shown from there – not 1.5 km ahead across gas stations and other exits. At junctions with tram tracks or closed lanes, lane count and highlighted lane are now right (ETS2 and ATS).
- **Map**: houses above tunnels and buildings whose yard or parking lot covered a road no longer sit on the road. In ATS, interstate ramps are drawn as motorway.
- **Map check**: every rebuild of the map is now also checked for lane data, junctions, buildings and signposts and compared with the current map – if something fails, the old map stays.
- **Dashboard**: whether the stack jumps to the notifications widget on fines, tolls and jobs can be turned off (Settings › Dashboard).

## 1.14.3 (2026-10-25)

- **No new desktop shortcut with every update**: updates no longer create the shortcut again – one you deleted stays gone. Whether there is one is up to you under Settings › Software update › "Desktop shortcut". (The update to 1.14.3 still runs the old way and creates it one last time.)

## 1.14.2 (2026-10-25)

- **Road Trip: courier jobs are shown**: ATS reports jobs by car differently from truck jobs – so CabPlay showed "No job". Now cargo, start, destination, pay and deadline appear in the Job app, in navigation and with the dispatcher; delivering counts just like truck jobs
- **Direct touch per vehicle**: the "On the display" calibration is saved for every truck and car separately – shared between ETS2 and ATS (`%APPDATA%\CabPlay\touch-vehicles.ini`). When you get in, the matching one applies automatically; a vehicle without its own calibration opens touch in the window. Your current calibration now belongs to the vehicle you're sitting in on the first start with 1.14.2
- **Miles**: with mph, the speed warning ("From +5") now works in mph and says so (before it counted in km/h); the spoken "The speed limit here is …" gives the limit in mph instead of km/h
- Times like "1 h 60 min" are gone – properly rounded it now says "2 h 0 min"

## 1.14.1 (2026-10-25)

- **In-game menu back on Ctrl+F8**: the CabPlay menu in the game opens with Ctrl+F8 (before: F8 alone). The plugin switches the old F8 setting over by itself; you can still pick another key in the menu under "Shortcuts"
- **Small roundabouts on the map**: narrow roundabouts (e.g. in Rijeka) were drawn like ordinary intersections – now they have their green island, at almost 1,000 places in ETS2. On two-lane roundabouts the island no longer covers the inner lane. A map you rebuilt yourself is rebuilt once for this
- Keyboard shortcuts now read "Ctrl" instead of "Strg" in English, Polish and Turkish (app and in-game menu)

## 1.14.0 (2026-10-25)

- CabPlay now also runs in **American Truck Simulator**. The app detects which game is running by itself – there's nothing to choose. The plugin goes into every game installed through Steam
- Its own **map of the USA**: the first time you play ATS with CabPlay, it builds the map from your game files (takes about five minutes, runs in the background)
- **US signs**: the speed limit as a white "SPEED LIMIT" sign, road numbers as Interstate, US Highway and State Route shields on the map
- **States** instead of countries: "Welcome to Nevada" with the state's truck speed limits, a notice before the state line
- **Units and clock as in the game** (new setting "Same as in the game", now the default): miles or kilometers, 12 or 24 hours – the way you set it in the game options. Money in dollars
- In ATS, instead of speed cameras (there are none), warnings for **weigh stations** and toll booths
- **Radio**: a new **USA** list with 26 stations (lots of country, plus rock, pop, hip-hop, NPR) and the stations from the ATS online radio
- **Wide displays without distortion**: in the Freightliner Cascadia, Western Star 57X, MAN TGX 2020 (ETS2) and other trucks with a wider or narrower navigation screen the picture was stretched – CabPlay now draws in the right shape
- **Road Trip**: courier jobs by car are shown correctly (cargo in kg, no trailer, no truck speed limits at state lines); the Bronco and F-150 have their own display shape, which CabPlay takes into account; Ford logo as the vehicle icon
- **Map error reports and lane data kept per game**: reports from ATS improve the ATS map, reports from ETS2 the ETS2 map – nothing gets mixed
- Uninstalling removes the plugin from both games
- **Units with Steam Cloud profiles**: settings are now read from the cloud profile in Steam or from the running game (before, an outdated copy was used for cloud profiles – also for automatic lights in ETS2)
- **Touch directly on the display**: on wide displays clicks now land in the right place (before e.g. Home instead of Settings)
- **Radio**: US stations (KISS FM, Z100 …) no longer show things like text="…" song_spot=… in the title; titles with an apostrophe ("Don't Stop") are no longer cut off; on wide displays the controls stay visible
- **Traffic lights on the map**: one icon per intersection, in its center (in ATS they were next to or behind the intersection)
- The flag at the delivery point (since 1.13.4) has been removed again – the destination shows the red pin as before, company names as usual
- **No more false roundabouts**: large intersections, fuel stations and toll booths got a green island on the map like a roundabout – in ATS at many intersections, in ETS2 at about 100 places. Only real roundabouts are detected now. CabPlay rebuilds an already created ATS map once for this
- **No false water in ATS**: rock and gravel ground counted as water (large lakes e.g. near Las Cruces, North Platte and Emporia), and European coastlines lay as "sea" in the middle of Texas and Kansas. Both are fixed, and terrain shapes and ground types are now right for ATS
- **Tidier map**: small towns without sign formatting in their names and without junctions or state lines as towns ("Jct I-25", "State Line"); national roads (e.g. French N and Croatian D roads) no longer shown as motorways; toll booths count for the right country; border notices along the route are detected more reliably

## 1.13.6 (2026-10-25)

- Software update fixed: "Update now" closed CabPlay without installing anything. Windows ended the update program right away before it started – so updating from within the app never actually worked. It now starts a different way, shows the "Updating CabPlay …" window and installs the new version
- Uninstalling from within the app (Settings › General) had the same bug and now works too; with an installation "for all users", Windows asks for administrator rights

## 1.13.5 (2026-10-25)

- Closed CabPlay by accident? The in-game menu (F8) now shows a "Start" button next to "CabPlay app": it starts CabPlay in the background just like when the game starts, without a window – the display is back after a second or two
- Plugin 1.9.2

## 1.13.4 (2026-10-25)

- Map: the drop-off point of your job is now shown as a red flag with the company name on the CabPlay map – like the flag on the in-game map. With a navigation route it sits at the end of the route, and it stays after you arrive. Without a job, the pin shows the route destination as before

## 1.13.3 (2026-10-24)

- Visible software update: while updating, a small window "Updating CabPlay …" with a progress bar shows what is happening (closing the app, installing the new version, updating the plugin). At the end it says "CabPlay is up to date" – or shows a hint if something went wrong. Before, the app just closed and nothing could be seen for half a minute

## 1.13.2 (2026-10-24)

- Software update: if CabPlay was installed "for all users", updating from within the app did nothing – the app just closed. Now Windows asks once for administrator rights and the update goes through. If something goes wrong, the app still restarts, and a log (`update\einspielen.log`) shows what happened
- "What's new" now shows **highlights** and `file names` properly instead of asterisks and backticks

## 1.13.1 (2026-10-24)

- The folder with the placeholder textures for the navigation display is now called `Documents\Euro Truck Simulator 2\CabPlay-Display` (previously `ETS2CarPlay`). The plugin creates it by itself when the game starts, switches your settings over and removes the old folder
- Plugin 1.9.1: the dashboard placeholders, which are no longer needed, are gone
- Uninstalling removes both folder names

## 1.13.0 (2026-10-24)

- New name: "ETS2 CarPlay" becomes **CabPlay** – app, desktop icon, installer, plugin and in-game menu. The interface in the truck stays the same
- Your settings, map data, AI models, logos and Spotify login move along automatically on first start (from `%APPDATA%\ETS2 CarPlay` to `%APPDATA%\CabPlay`)
- The plugin is now called `cabplay.dll` (version 1.9.0). The app replaces the old `ets2_carplay.dll` by itself as soon as the game is closed and keeps your shortcuts, screen and touch settings
- The installer is now called `CabPlay-Setup-<version>.exe`, the ZIP `CabPlay-<version>.zip`. The program file is `CabPlay.exe`
- Settings backups (Settings › General › Back up settings) from older versions can still be loaded

## 1.12.3 (2026-10-24)

- Voice assistant: the app now loads the local AI only once the game has finished loading and is running – no longer in the middle of the loading screen, where the game and the language model were loading onto the graphics card at the same time
- The app crashed on exit when the AI voice was loaded (invisible to you, but it left a large crash report every time) – the voice is now released properly first
- New log `app.log` in the data folder (`%APPDATA%\ETS2 CarPlay`): startup, connection to the game, errors and crashes of child processes. Useful when reporting problems. Crash reports stay on your PC and are never uploaded

## 1.12.2 (2026-10-21)

- Lights: with automatic lights, the app correctly detects darkness again. The game only dims the dashboard backlight at night (1.0 during the day, about 0.8 at night), so it always counted as "lights on" – "By headlights", the light indicator and "Dimmer at night" were in night mode during the day too
- "Dimmer at night" now dims in every color scheme (with "Light" the switch did nothing), a bit more with "Light", and is also visible in the window on the PC
- Formula 1: if the previous data service (Jolpica) is unreachable, calendar, results and standings come from OpenF1 automatically – instead of "No connection to the sports service"
- Navigation settings and README: note that distances for turns, lanes and traffic lights are the real distance on the road – the game's navigation counts in compressed game kilometres (about 1:19 in the countryside)
- Less load on high refresh rate monitors: the window on the PC only asks for a frame as often as the map draws (previously more than 500 times per second at 540 Hz)
- Plugin 1.8.1: leftovers of the removed dashboard and custom screens taken out (no more "Custom-Render-Patch nicht gefunden" warning in the game log)

## 1.12.1 (2026-10-21)

- "Apple" icon set: new Music icon in the style of iOS 27.2 – black note on white, white note on black in the "Dark" icon style. The note follows Apple's design (tilted oval note heads, slim stems, bold beam)

## 1.12.0 (2026-10-21)

- New in-game plugin menu in CarPlay style: status, GPS display (resolution and frames per second at a tap), touch, shortcuts and start at a glance. Changes apply and save right away
- The menu now opens with F8 (the only F key the game doesn't use). Ctrl+F8 still works
- Plugin cleaned up: dashboard and custom screens, window sources and the fingerprint search from the predecessor plugin are gone – CarPlay runs on the GPS display as before
- New app icon in the style of the start screen, and the start screen itself with a larger symbol
- Sports: the live ticker reports kick-off and goals faster – during a match it checks every 15 seconds (previously up to 5 minutes)
- New setting "Logos" (General): save club crests and truck brands on this PC (deleted after 30 days without being shown, at most 40 MB) or load only. The app's cache no longer grows to hundreds of MB
- ZIP version: "Deinstallieren.exe" instead of the .cmd file, with questions in regular windows
- Translations: "Straight ahead" in the navigation banner, "Motorway" on the speed limit sign, "Goal" in the sports widget, "Roadside assistance" and "Along the route" in the map settings are now translated in English, Polish and Turkish; "Euro Truck Simulator" no longer turns into "euros Truck Simulator"

## 1.11.1 (2026-10-20)

- Border crossing: "Welcome to …" now appears at the actual border – no longer too early, with the wrong country or randomly in between. The app uses the country of the road you are driving on instead of the nearest city (which is often in the neighboring country near a border)
- Fuel & Rest: the diesel price therefore also shows the right country near borders

## 1.11.0 (2026-10-20)

- New languages: Polish and Turkish (Settings › General › Language) – interface, dispatcher, navigation announcements and the AI voice assistant. Olivia and the other AI voices also speak Polish and Turkish
- Installer in German, English, Polish and Turkish; the app starts in the language chosen during setup
- With any language other than German, the plugin's in-game menu is in English
- English: turn announcements and job messages are now read out fully in English, country names in English, missing texts added
- Edit home screen: drag icons over the edge onto another page and drop them on free spots
- Sports settings: favorite teams with name and crest, followed matches can be removed there
- Radio: new stations KIIS FM, Power 105.1, Q104.3, YOU FM, Antenne Bayern Top 40 and Radio Bollerwagen; I LOVE stations with readable names
- Less memory: the language model on the graphics card needs about 0.8 instead of 2.9 GB, the AI voice is unloaded after 10 minutes without speaking
- The game closes via Steam without delay again
- App icons: the dashboard is no longer in the list

## 1.10.2 (2026-10-20)

- Map: company sites, ports, dealers and fuel stations show their halls and buildings (often empty areas before), with matching heights for the 3D view
- Map: railways as an option (Settings › Maps › Map content)
- Map: "Color roads by type" is now a switch, off by default – in the Google style all roads then look the same. Turn it on if you like the white city streets
- Map: road width uses the real median (some roads were too wide or too narrow), port structures and ships are in the right place (better shoreline in ports)
- Lane guidance: more accurate on roads without a measured junction
- Clearer settings: maps split into "Map content" and "Navigation & alerts", own page "Driving data & map errors"
- The GitHub buttons now say that a GitHub account is needed

## 1.10.1 (2026-10-19)

- Lane guidance: the dot under your current lane is now correct. The app used to estimate the median width from the road type and was often half a lane off, so the dot showed the left lane while you were driving on the right. The median is now measured at the junctions when the map is built. The route line also sits more accurately on the lane
- Radio: volume now follows how loudness is perceived. Low values are really quiet (1 % is practically silent), and the whole slider range is usable. If you listened at a low level before, turn it up a little
- Quitting: the app closes right after the game ends, so Steam no longer shows ETS2 as running for almost a minute
- Voice command "nearest fuel station": the distance is now given in game kilometres, like in the fuel app

## 1.10.0 (2026-10-19)

- Night: the app learns sunrise and sunset from the game. With automatic headlights it remembers when the lights go off in the morning and on in the evening, and uses those times instead of fixed hours. This also adapts to mods with different sun times
- Music: the Spotify volume control (Windows mixer) has been removed again. If you used it: set Spotify back to 100 % in the Windows volume mixer

## 1.9.9 (2026-10-19)

- Map: buildings have their real footprint from the game's models (annexes, corners, round silos) instead of a rectangle, and sit in the right place. Before, some were up to 40 m off, for example across a road. 3D buildings use the real outlines too
- Map: buildings are clearly visible in the dark Google style, company sites no longer look like a gray veil, 3D buildings stay calm (silos and towers no giant blocks)
- Fuel & Rest: distances in game kilometres like the navigation and the range (ETS2 compresses the world, the scale is measured live). Times at fuel stations and rest areas are more accurate too
- Navigation: signposts no longer show game identifiers ("traffic_rule…")
- Lights: with automatic headlights in the game, the app detects whether the headlights are really on (via the dashboard backlight). Matters for "By headlights", "Dimmer at night" and the indicator light. Night by clock is now 20:30–5:00
- Music: Spotify volume right in the Music app (tap the speaker icon). Works through the Windows mixer, no Spotify account needed
- Phone and Messages show a red counter on the icon. Missed calls only count new ones until you open the call list
- Display correction "Balanced" dims white more so the display in the cab doesn't glare
- The plugin is now reliably updated after the game closes (before, the old one sometimes stayed)

## 1.9.8 (2026-10-19)

- Direct touch: the mouse goes back to the game while it is paused (Esc menu, full-screen map, job market) or an exterior camera is active. Touch comes back by itself afterwards. Can be turned off in the direct-touch bar ("Free mouse")
- Optional: Spotify and radio pause while the game is paused and continue afterwards (Settings › Music › "Pause when the game pauses")
- Optional: the display in the truck dims at night like in a real car (Settings › Display & Brightness › "Dimmer at night")

## 1.9.7 (2026-10-19)

- Map in Google style: road colors by type, like Google Maps in CarPlay. City streets white with a gray edge; main roads, multi-lane roads and motorways blue-gray
- Map: motorway interchanges look calmer when zoomed out. Carriageways that run close together merge into one band instead of thin stripes
- Map: company sites, fuel stations, rest areas and junction islands show their sub-areas like the game map (yard, parking, green)
- Optional: 3D buildings in the tilted view (Settings › Maps)
- Optional: the game's viewpoints and small towns on the map (Settings › Maps)
- Navigation: small towns help match the signposts, so the direction matches the sign more often
- Navigation: painted turn arrows only where every arrow clearly sits on its own lane
- Navigation: if you are already indicating towards the right lane, there is no "Please keep left/right" anymore
- Vehicle app: indicator lights like in the cab (indicators, hazards, lights, high beam, beacon, wipers, retarder) and warning lights with values (air pressure, oil pressure, engine hot, battery, AdBlue). Real problems while driving trigger a notification
- New "Live ticker" widget: the match you follow or a match of your favourite teams right on the dashboard
- Sports: kick-off time with date ("Today 18:30", "Tue 21.10. 18:45")
- Music: tapping the cover on the dashboard always opens "Now playing"
- Software update now shows everything new in the installed version and earlier versions. Updates are checked at every start (at most every three hours)
- Faster: the color scheme is no longer fully recalculated 20 times per second. Plus smaller clean-ups

## 1.9.6 (2026-10-18)

- Map: fields, rock, sand and snow from the game's terrain, with smooth, rounded edges. Subtle in the Google style, like Google Maps. Can be turned off under Settings › Maps ("Fields, rock & sand")
- Map: forests now also come from dense groups of trees. Single trees along roads and in gardens are left out
- Map: motorway rest areas and parking rows are drawn
- Zoomed in close: direction arrows on the lanes before junctions, like painted ones. Before junctions and exits the lane lines are solid instead of dashed
- Navigation: cloverleaf and flyover exits are now "Exit right" instead of "Sharp right". Lane guidance orders branches by lane position (no more wrong arrows at forks)
- Navigation: "Please keep right/left" announcement, the destination display has two lines like the turns
- Optional: curve warning when you are too fast before tight curves (Settings › Maps)
- Tram tracks no longer count as lanes
- Sports: 12 more leagues: Women's Bundesliga, Europa League, Conference League, Championship, Serie A, Ligue 1, Eredivisie, Liga Portugal, Austria, Switzerland, Süper Lig and the NFL. Premier League and LaLiga now come from more up-to-date data. With live clock, goal scorers and tables
- Sports: tap a match for a live ticker for just that match, tap again to turn it off
- Sports: reorder leagues by dragging (press and hold a league in the app, or use the ≡ handle in Settings) and hide single leagues
- "Improve navigation" collects driving data on request (route, lane choice, turns) as a basis for better lane guidance

## 1.9.5 (2026-10-18)

- Turns now come from the game's junction data (lane directions and the AI's turn signals). City turns, junctions close together and the last turn before the destination are no longer missing
- Signposts: exits show the road number as a shield and the destination from the real signs, e.g. "Exit right · A1 towards Linz". The voice says it the same way
- Entering the company site: "Turn left · into the site: Company", and the destination shows the company name
- Lane guidance only appears once the lanes reach you. On rest areas, ramps or acceleration lanes you no longer see the motorway lanes beyond
- The route line moves into the lane you need earlier. The other lanes show their real direction (main road straight instead of slanted)
- Marker under the lane you are in: blue = right lane, orange = change lanes. Can be turned off under Settings › Maps
- New "Sports" app: Bundesliga, 2. and 3. Liga, DFB Cup, Champions League, Premier League, LaLiga and Formula 1, with live scores, tables and standings. Favourite teams get a live ticker as notifications
- The vehicle icon shows the logo of the brand you drive (in color, dark and clear). Can be turned off under Settings › App Icons
- Optional: improve lane guidance. The app remembers places where the recommendation doesn't fit, and you can share them on GitHub
- Fixed: notifications in the "Clear" icon style had an invisible app icon

## 1.9.4 (2026-10-18)

- The route line follows the real lane through roundabouts and on- and off-ramps and sits on the lane you need
- Lane guidance looks ahead across several junctions like the game does. Lanes now also show where you go straight and the lanes split, and the other lanes show their own direction
- If the next turn is more than 2 km away, the navigation shows "Straight", with the turn small next to it
- Notice before borders: truck speed limits, tolls, diesel price and time zone of the next country
- Notice before steep climbs and descents, with an elevation profile and advice depending on weight
- Both appear in the navigation and on the dashboard and can be turned off under Settings › Maps, with or without voice
- Optional turn announcements by the app itself (Settings › Maps), earlier on motorways, later in town
- Leaving the route: "Recalculating route" until the game sends the new route
- Speed cameras, weigh stations and toll booths now come as normal notifications
- Setup on first start: game and plugin, controls, voice, map
- Pronunciation: kilometers, decimals and large numbers sound more natural, plus a list for the English voice. Olivia is marked as the recommended voice
- More variety in calls, plus a few new secret numbers
- Faster: speech is computed on its own thread, so the display no longer stutters while speaking. Map data loads much faster at startup
- Fixed: settings and lists jumped to the top after changes, light/dark needed two clicks, video volume and Twitch, Back in the map menu

## 1.9.3 (2026-10-18)

- Twitch streams now start on their own. Pause and volume also work for Twitch
- Video volume: the percentage was blank after tapping, and new videos started at full volume instead of your setting
- Phone remote: the picture is much smoother now (before, sometimes only 2 frames per second)
- Roundabouts: the instruction stays on screen after entering and counts down to your exit
- The speed in the navigation turns orange once you are above your speed warning setting. In the Google style it always stayed white before
- "By headlights" now also works with the game's automatic lights
- Map style and icons go together: Apple Maps brings the Apple icons, Google the Google Maps and Spotify icons
- Fixed: light/dark needed two clicks
- Fixed: in the map menu, Back after "More …" went to the settings instead of the map
- Fixed: settings and lists (radio, messages, places, calendar, video) jumped to the top after every change and during downloads
- The map no longer redraws everything after a setting change and uses less memory

## 1.9.2 (2026-10-18)

- Fixed: after tapping a result in the settings search, the whole picture was shifted. This could also happen when switching something far down in a long list
- Fixed: version 1.9.1 started with a blank screen only (1.9.1 has been withdrawn)

## 1.9.0 (2026-10-18)

**Voice**

- Olivia and the other AI voices sound cleaner (more processing steps, still under half a second per navigation sentence)
- Pronunciation list: numbers, times and prices are spoken correctly ("one euro sixty-nine", "fourteen thirty", "the second exit"), abbreviations are spelled out, road numbers read properly
- Places use the names a German navigation system uses (München, Köln, Kopenhagen …), foreign places and the game's companies are easier to understand. All cities and companies in the game were checked
- Voice list tidied up: the old voice Kerstin is gone (if you used it, you now get Olivia), the Windows voices are now labelled "Katja (Windows)" etc.

**Settings**

- New search at the top of the settings: finds every option, including sub-pages. A result opens the page and highlights the row
- On the truck screen there is an on-screen keyboard for it, docked at the bottom like in CarPlay, with umlauts, numbers and symbols

## 1.8.0 (2026-10-17)

**Navigation**

- Roundabouts are announced with the exit number ("Roundabout, exit 2")
- Fewer false turn prompts: bends and loop ramps no longer count as turns. The app uses the turn signal data of junctions from the game files for this
- Motorway exits now say "Exit right/left", forks still say "Keep right/left"
- The route line stays on your own carriageway and is smoother, without jumps to the middle of the road
- An uncoupled trailer is shown on the map

**Map**

- Water is more accurate in many places, Amsterdam among them. The game's ground data was read the wrong way before
- New: "Learn while driving". If you drive where the map shows water (ports, company yards), it becomes land the next time the map is rebuilt. The data stays on your PC
- Map menu: "Back" no longer jumps to the dashboard, clearer choices in "Report a map error", arrival time in the same glass as the sidebar

**Voice**

- Ten new voices for announcements, dispatcher and assistant, for example Olivia. They run right inside the app on the processor, also on mid-range PCs without a strong graphics card. Download under Settings › Voice assistant › Voice (about 400 MB)

**Other**

- Video: Twitch links work, own buttons for pause, seeking and volume
- Touch mode: the mouse pointer hides after 3 seconds without movement (plugin 1.6.0, installed by the app)

## 1.7.1 (2026-10-17)

- Google map style: the position arrow is bigger, and the white disc around it is slightly see-through like in Google Maps, so you can still see the road underneath

## 1.7.0 (2026-10-17)

- Radio app with more than 90 stations: German, English, I LOVE RADIO, the stations from your game and your own. The current song shows title and cover, volume goes in small steps (hold for big ones), and the steering wheel buttons switch stations. Radio and Spotify stop each other
- Lyrics in the music app, scrolling along with the song
- Spotify shows what's playing and can be controlled even when the game isn't running
- Map: bridges visibly sit above the roads below, roads are as wide as their lanes, one-way roads and ramps have arrows, and close up there are lane markings
- Hidden roads and secret shortcuts can be shown separately. Both are off by default, and railway tracks and footpaths are never drawn as roads
- New dark design for the Apple map style
- The app uses a lot less CPU. GPU transfer is now on by default, and the editor stops working while it's minimised or behind the game
- Settings tidied up, the map settings are now sorted into groups
- Fixed: calls ended right away, the speed display jumped, the weather sometimes didn't load, station logos broke in the middle of a word

## 1.6.0 (2026-10-17)

- AI voice assistant (optional): hold the Home button and just talk, e.g. “Will I make the delivery?”, “Play something by AC/DC” or “Call roadside assistance”. Answers come from your game data (job, route, fuel, breaks, weather), and the assistant can open apps, control music and make calls. It understands German and English and answers in the app language
- AI phone calls: the dispatcher, traffic radio, roadside assistance and co. talk to you. Tap the microphone after the greeting and just ask
- Everything runs on your PC: free, no account and no internet after the download. It is only downloaded if you want it (Settings › Voice assistant): standard about 3 GB, compact about 1.5 GB for weaker PCs. You can remove it at any time
- Natural voice “Kerstin” (optional, about 150 MB): reads out the dispatcher, navigation hints and answers and sounds more natural than the Windows voices. Works without the language model too and can be removed at any time
- New call screen like CarPlay: large picture, call duration, mute, hang up and, for AI calls, a transcript. An incoming call appears as a pill at the bottom and opens with a tap; the Home button makes it small again
- More fixed voice commands: more phrasings, plus time, fuel level, delivery deadline, calling contacts and “Repeat”
- Edit the home screen: hold the page dots at the bottom and the icons jiggle like on the iPhone. This now also works in the game and in the touch window

## 1.5.1 (2026-10-17)

- Map: “Sea” and “Rivers & lakes” can be turned on and off separately, each with its own icon. “Rivers & lakes” is marked as experimental because the game’s water data is incomplete
- Map: much less false water. Trees, buildings, fuel stations, parking areas, companies, bus stops, raised quays and riverside paths, plus quay walls, piers and harbour facilities from the game’s models now count as land. Vlorë, Heraklion and Rotterdam no longer sit in the water, and the harbours of Gothenburg, Frederikshavn and Palermo show their quays
- Report a map error: choose what is wrong: “Water here, but land in the game”, “Land here, but water in the game” or “Something else”. On the next map rebuild the reports are checked against the game data and applied
- Settings > Map errors: shows how many reports have been applied. From there you can rebuild the map with your reports, open the folder or report the latest one on GitHub
- Map check after game updates: additional fixed checkpoints at previously broken spots
- Phone: there are a few secret numbers. Just try dialling 😉

## 1.5.0 (2026-10-17)

- Map: bus stops from the game (can be turned off)
- Bus mode (Coach DLC): vehicle and job apps recognise coaches – no trailer, “trip” instead of cargo, arrival deadline, matching dispatcher messages
- Map: company and city names from active mods (e.g. real company names) – can be turned off
- Much smoother map: roads and areas are drawn in the background, the UI only blends in finished tiles; smaller map file (46 instead of 49 MB), loads faster and uses less memory
- Map: water errors fixed – no more false water over Florence, the town of Borlänge no longer sits in the river
- Map: “Report a map error” in the map menu saves position and picture so wrong spots can be fixed
- After game updates the regenerated map is checked automatically; if it fails, the previous map is kept
- Touch window (Ctrl+Alt+M): shows the picture without the cockpit image correction – no longer too dark, the cockpit display stays corrected
- Fixed: empty turn banner in the Google map style when no route is active
- Under the hood: code split up and covered by automated tests for the map data

## 1.4.0 (2026-10-17)

- Map: company, service and dealer sites plus quarries, company names when zoomed in (both can be turned off)
- Map: rivers, lakes, canals, harbours and sea surfaces straight from the game; coastlines from the game's terrain heights – much more accurate
- Map: drivable roads the game hides on its own map (residential areas, access roads) are now drawn; pure scenery roads optionally dashed
- Map: more coherent green areas, buildings without crossing outlines, Google colors (light and dark) like in CarPlay, narrower grey roads
- Navigation: no more “turn” announcements in ordinary bends; direction in the nav widget on its own, readable line
- Speed camera warning as a bold warning card
- Direct touch: more accurate in curves (cab tilt is compensated), top bar always/small/hidden, logging can be switched on
- Fixed: signal bars stayed empty in the game; empty turn banner when opening the map
- More compact map file

## 1.3.0 (2026-10-17)

- Map: building outlines, sea and lakes, forests, meadows & bushes (each can be turned off), roundabouts as rings, ferry and train lines
- Traffic lights like Google Maps: icons at junctions along the route, traffic light hint with remaining time in the navigation
- Map icons as pictograms (service, dealer, weigh station, ferry, train, fuel)
- Navigation: correct arrow right after the route start, nav widget with turn and direction on separate lines, long texts shrink instead of being cut off
- Updates download automatically and install when you quit (plugin included), “What’s new” in Settings, checksum (SHA-256)
- Notification banners can be turned off per type, phone control with QR code
- Redesigned in-game menu, now also in English
- Direct touch: steadier in curves, top bar always / small / hidden, logging can be switched on for testing
- Status bar: iOS-style charging bolt, bolder signal bars
- New app icon

## 1.2.0 (2026-10-16)

- Installer (setup): choose any folder, German/English, uninstall via Windows “Apps”
- English app (Settings › General › Language), including English announcements
- Metric / US / UK units (mph, mi, °F, gal, lb) and 12/24-hour time
- Google Maps style like CarPlay: turn card top left, arrival bottom left, speed top right; new light/dark colors
- Reworked Apple Maps dark, notifications like CarPlay (wider, at the bottom, with a check button)
- Uninstall from the app, tidied-up settings

## 1.1.0 (2026-10-16)

First public release.
