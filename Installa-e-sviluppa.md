# Installare e sviluppare Expanse
Questa pagina è dedicata al setup locale del progetto con i tool da usare

## Installare Docker
È consigliabile l'installazione di Docker principalmente per mantenere il tuo PC pulito dopo aver sviluppato.

Guida di installazione per Windows Pro, Enterprise, e Education: https://docs.docker.com/docker-for-windows/install/

Guida di installazione SOLO per Windows Home: https://docs.docker.com/docker-for-windows/install-windows-home/

Di base ti servirà un processore a 64-bit con [SLAT](https://en.wikipedia.org/wiki/Second_Level_Address_Translation) e Hyper-V + feature Containers Windows abilitati

## Variabili di sviluppo locali

### Variabili D'ambiente

Parte delle variabili si ottengono da [Discord App Panel](https://discord.com/developers/applications)

 - `DISCORD_AUTHORIZE_URL` : Link di login a discord
 - `DISCORD_CLIENT_ID`
 - `DISCORD_CLIENT_SECRET`
 - `DISCORD_ADMIN_USER_ID`: Lista ID account amministratori per scaling privilegi

### `local.properties` di root

- `server.local.url`: Url server
- `server.local.port`: Porta server

### `network_security_config.xml`
File per lo sviluppo locale

Creare il folder `xml` con path `app/src/main/res/`, creare il file `network_security_config.xml`
e incollare 
```
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">[rimpiazza con server.local.url ]</domain>
    </domain-config>
</network-security-config>
```