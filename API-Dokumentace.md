Tato API vrstva poskytuje několik REST endpointů (vše vrací JSON, pokud není uvedeno jinak):  
Funkce terénu funguje pouze v rámci CZ a okolí!

---

### `/api/node_activity` (GET)
Vrací informace o aktivitě uzlů v síti za posledních 15sec.

---

### `/api/chat` (GET)
Vrací zprávy chatu (datum vytvoření, odesílatel, text atd.).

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
Vrací poslední MQTT data.

---

### `/api/qr` (GET)
Generuje QR kód pro sdílení konkrétního uzlu.  
Parametry:  
- `id` (HEX identifikátor uzlu)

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
- `id` (HEX nebo INT identifikátor uzlu)

---

### `/api/relay_points` (GET)
Vrací možné relay body na trase, pro překlenutí kopců atp.  
Parametry:  
- `from_lat`, `from_lon`, `to_lat`, `to_lon` (float)
- `max_relays`
- `deviation_percent`

---

### `/api/node_history` (GET)
Vrací historii polohy.  
Parametry:  
- `id` (HEX nebo INT identifikátor uzlu)

---

### `/api/snr_history` (GET)
Vrací historii polohy.  
Parametry:  
- `id` (HEX nebo INT identifikátor uzlu)
- `days` (požadovaný počet dnů)

---

### `/api/telemetry` (GET)
Vrací historii telemetrie v časovém rozsahu  
Parametry:  
- `id` (HEX nebo INT identifikátor uzlu)
- `type` (jedna z voleb: node, env, rad)
- `from` (TimeStamp OD)
- `to` (TimeStamp DO)

---