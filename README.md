# Time Quality for Mac

A menu bar app that records which apps and websites you use, and shows today's time and a quality score. It can also compare your planned blocks from the calendar with what you did.
It needs macOS 15 or later. macOS 26 with Apple Intelligence gives the best automatic ratings.

During a planned block, it closes what doesn't belong to it, unless the work that you are doing needs it. It sees by itself what that is.
What belongs to a block can be described in your own words, from its menu or on its Plan page.
From 11 PM to 6 AM, it closes everything that is unproductive, although nothing is planned.
What can matter at night stays open, such as messages and anything about health and safety.
Pages and apps are checked in the background, so nothing covers them meanwhile.

On a Mac with an Apple chip, an AI helps with that: [Gemma 4](https://ai.google.dev/gemma) by Google is downloaded once (3.1 GB)
and runs on that Mac with [llama.cpp](https://github.com/ggml-org/llama.cpp). It never sends anywhere what you open or search.

## Install

1. [Download Time-Quality.dmg](https://github.com/Phonginhere/time-quality-updates/raw/main/Time-Quality.dmg) and open it.
2. Drag Time Quality onto the Applications folder. If it says the app is open, quit Time Quality from the menu bar first.
3. Open Time Quality from Applications. macOS says it can't check the app. Click **Done**.
4. Open System Settings > Privacy & Security, scroll down, and click **Open Anyway**. Confirm to open the app.
5. Follow the setup window.

macOS shows that warning because the app isn't registered with Apple, which needs a paid developer account.

After this, the app finds new versions here and installs them by itself, once nothing is planned and none of its windows is open.
To have one sooner, click **Update Ready** in its menu.
It only installs updates signed with the same key as itself.
If macOS doesn't let it replace itself, it says why and shows the new version in a folder, ready to be dragged onto Applications.

The app comes with a list of distracting websites, put together from [UT1 Blacklists](https://dsi.ut-capitole.fr/blacklists/index_en.php) and the
[Chrome UX Report](https://github.com/zakird/crux-top-lists), both CC BY-SA 4.0, and [domain-list-community](https://github.com/v2fly/domain-list-community), MIT License,
with changes. The list is available under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
