# API Dokumentace

Tato API vrstva poskytuje několik REST endpointů (vše vrací JSON, pokud není uvedeno jinak):

---

### `/api/node_activity` (GET)
Vrací informace o aktivitě uzlů v síti.

---

### `/api/chat` (GET)
Vrací historické chatové zprávy (datum vytvoření, odesílatel, text atd.).

---

### `/api/terrain` (GET)
Generuje výškový profil mezi zadanými souřadnicemi.  
Parametry:  
- `from_lat`, `from_lon`, `to_lat`, `to_lon` (float)

---

### `/api/highest_point` (GET)
Hledá nejvyšší bod v daném okolí.  
Parametry:  
- `lat`, `lon` (float)  
- `perimeter` (volitelné, výchozí 5000, vzdálenost v metrech)

---

### `/api/elevation` (GET)
Nadmořská výška na zadaných souřadnicích.  
Parametry:  
- `lat`, `lon` (float)

---

### `/api/logs` (GET)
Vrací logy uložené v databázi.

---

### `/api/qr` (GET)
Generuje QR kód pro nastavení konkrétního uzlu.  
Parametry:  
- `id` (string)

---

### `/api/los_grid` (GET)
Vypočítá viditelnost (line-of-sight) kolem místa s daným poloměrem.  
Parametry:  
- `lat`, `lon` (float)  
- `perimeter` (float, v metrech)

---

### `/api/node_detail` (GET)
Vrací podrobné informace o konkrétním uzlu.  
Parametry:  
- `id` (HEX identifikátor uzlu)

---