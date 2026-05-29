## Obiettivo
Modellare la struttura di una tabella per memorizzare tutti i dati riguardanti delle auto usate messe in vendita da un concessionario. 

## Tabella: `cars`
| Nome colonna | Tipo | Attributi | Indici |
|---|---|---|---|
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT, NOT NULL, UNIQUE | PRIMARY |
| `brand` | VARCHAR(50) | NOT NULL | INDEX |
| `modello` | VARCHAR(80) | NOT NULL | INDEX |
| `versione` | VARCHAR(100) | NULL |  |
| `anno_produzione` | YEAR | NOT NULL | INDEX |
| `data_produzione` | DATE | NULL |  |
| `kilometraggio_km` | INT | NOT NULL | INDEX |
| `tipo_carburante` | VARCHAR(30) | NOT NULL | INDEX |
| `cambio` | VARCHAR(30) | NOT NULL | INDEX |
| `cilindrata_cc` | SMALLINT | NULL |  |
| `potenza_kw` | SMALLINT | NULL |  |
| `classe_emissioni` | VARCHAR(20) | NULL | INDEX |
| `porte` | TINYINT | NULL |  |
| `posti` | TINYINT | NULL |  |
| `tipo_carrozzeria` | VARCHAR(50) | NULL | INDEX |
| `colore` | VARCHAR(40) | NULL |  |
| `prezzo` | DECIMAL(10,2) | NOT NULL | INDEX |
| `prezzo_trattabile` | TINYINT | NOT NULL, DEFAULT 0 |  |
| `precedenti_proprietari` | TINYINT | NULL |  |
| `stato_auto` | VARCHAR(50) | NOT NULL | INDEX |
| `descrizione` | TEXT | NULL |  |
| `numero_telaio` | CHAR(17) | NULL, UNIQUE | UNIQUE |
| `targa` | VARCHAR(10) | NULL, UNIQUE | UNIQUE |
| `stato_disponibilita` | VARCHAR(30) | NOT NULL, DEFAULT 'disponibile' | INDEX |
| `citta` | VARCHAR(80) | NOT NULL | INDEX |
| `provincia` | CHAR(2) | NOT NULL | INDEX |
| `garanzia` | TINYINT | NOT NULL, DEFAULT 0 |  |
| `mesi_garanzia` | TINYINT | NULL |  |
| `data_creazione` | DATETIME | NOT NULL | INDEX |
| `data_aggiornamento` | DATETIME | NULL |  |