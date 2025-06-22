Mesh Info API – Dokumentace
Tato služba poskytuje několik REST API endpointů. Všechny endpointy vrací JSON odpověď. Níže najdete stručné vysvětlení, k čemu slouží jednotlivé cesty a jaké parametry očekávají.

/api/node_activity (GET)
Popis: Vrací informace o aktivitě jednotlivých uzlů.
Parametry: Žádné.
Odpověď: Pole objektů reprezentujících aktivitu uzlů.

/api/chat (GET)
Popis: Vrací uloženou historii chatových zpráv.
Parametry: Žádné.
Odpověď: Pole objektů (datum vytvoření, odesílatel, text, doplňující informace o uzlu).

/api/terrain (GET)
Popis: Vypočítá a vrátí výškový profil terénu mezi dvěma souřadnicemi.
Parametry:

[from_lat](vscode-file://vscode-app/c:/Users/quadr/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): zeměpisná šířka počátečního bodu (float)
[from_lon](vscode-file://vscode-app/c:/Users/quadr/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): zeměpisná délka počátečního bodu (float)
[to_lat](vscode-file://vscode-app/c:/Users/quadr/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): zeměpisná šířka cílového bodu (float)
[to_lon](vscode-file://vscode-app/c:/Users/quadr/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): zeměpisná délka cílového bodu (float)
Odpověď: Seznam výškového profilu, formátovaný jako JSON.
/api/highest_point (GET)
Popis: Vyhledá nejvyšší bod v zadaném okruhu.
Parametry:

[lat](vscode-file://vscode-app/c:/Users/quadr/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): zeměpisná šířka (float)
[lon](vscode-file://vscode-app/c:/Users/quadr/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): zeměpisná délka (float)
[perimeter](vscode-file://vscode-app/c:/Users/quadr/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): poloměr vyhledávání v metrech (když není zadán, výchozí 5000)
Odpověď: Seznam/objekt s nejvyšším bodem v okolí, nebo chyba.
/api/elevation (GET)
Popis: Zjistí nadmořskou výšku na zadaných souřadnicích.
Parametry:

[lat](vscode-file://vscode-app/c:/Users/quadr/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): zeměpisná šířka (float)
[lon](vscode-file://vscode-app/c:/Users/quadr/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): zeměpisná délka (float)
Odpověď: JSON s informacemi o výšce (pokud je k dispozici).
/api/logs (GET)
Popis: Vrací logy uložené v databázi.
Parametry: Žádné.
Odpověď: Pole objektů obsahujících logové záznamy.

/api/qr (GET)
Popis: Generuje QR kód pro nastavení konkrétního uzlu.
Parametry:

[id](vscode-file://vscode-app/c:/Users/quadr/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): identifikátor uzlu (string)
Odpověď: Obrázek ve formátu PNG, který je odesílán přímo v odpovědi.
/api/los_grid (GET)
Popis: Vypočítá viditelné body kolem dané pozice ve vybraném rozsahu.
Parametry:

[lat](vscode-file://vscode-app/c:/Users/quadr/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): zeměpisná šířka (float)
[lon](vscode-file://vscode-app/c:/Users/quadr/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): zeměpisná délka (float)
[perimeter](vscode-file://vscode-app/c:/Users/quadr/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): poloměr vyhledávání v metrech (float)
Odpověď: Seznam objektů s viditelnými body („lat“, „lon“).
/api/node_detail (GET)
Popis: Získá detailní informace o konkrétním uzlu.
Parametry:

[id](vscode-file://vscode-app/c:/Users/quadr/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): HEX identifikátor uzlu
Odpověď: JSON objekt se jménem, rolí, hardware, aktivitou a polohou uzlu.