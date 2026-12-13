# zbgis-visualiser
This tool allows visualization and information fetching of all E &amp; C-ground plots for a given name in Slovak Cadastre of Real Estate (zbgis.skgeodesy.sk)

## Requirements
- Chrome, Microsoft Edge, Safari, Opera Next or Firefox browser
- A userscript manager: [Tampermonkey](https://www.tampermonkey.net/index.php) or [Violentmonkey](https://violentmonkey.github.io/)

## Installation
1. Install the [Tampermonkey](https://www.tampermonkey.net/index.php) or [Violentmonkey](https://violentmonkey.github.io/) browser extension
2. In the Tampermonkey **Settings** tab, **General** section, set **Config mode** to ```Advanced```
3. In the Tampermonkey **Settings** tab, **Security** section, set **Allow scripts to access cookies** to ```All``` and click **Save** button under the section
4. Open [zbgis-visualiser.user.js](https://raw.githubusercontent.com/palsoft333/zbgis-visualiser/refs/heads/main/zbgis-visualiser.user.js) and confirm the installation

If you installed an older version (```zbgis-visualiser.js```), remove it and install the script again, as the file name has changed.

## How to use it
1. visit [https://zbgis.skgeodesy.sk/mapka/sk/kataster](https://zbgis.skgeodesy.sk/mapka/sk/kataster)
2. at the right side of the screen you should see a green button indicating that the ZBGIS Visualiser is working (you can stop the script anytime by clicking the button):
<img width="55" height="170" alt="image" src="https://github.com/user-attachments/assets/84ab6a4f-707e-44a6-9965-00bd622ab1fe" />

3. type the city (cadastral unit) into the search bar and lock it with the lock icon on the right
<img width="445" height="104" alt="image" src="https://github.com/user-attachments/assets/d880049d-f04d-42fa-9ec6-784d97d8216d" />

4. type person in the search bar and select appropriate search result
5. for the very first run of the script, you may be asked to ```Always Allow``` the script to access the webpage
6. if a CAPTCHA is needed, the script shows a notice at the top of the page. Solve the CAPTCHA (click on the map if it is not shown) and loading will continue automatically


## What information I could get?
- you will be shown all of E (red) & C (blue)-ground plots on the map with their numbers and all of the shares calculated:
  
<img width="1445" height="853" alt="image" src="https://github.com/user-attachments/assets/5eff18c0-4d71-49f2-9c72-a01c2d14e3fb" />

- you can export the final map with all the plots to PNG file by clicking on the "blue photograph" icon (be aware that it can take longer time depending the number of plots and map size)


Any help testing and/or pull requesting greatly appreciated.

If you like it:<br>
<a href="https://www.buymeacoffee.com/palsoft" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/default-orange.png" alt="Buy Me A Coffee" height="41" width="174"></a>
