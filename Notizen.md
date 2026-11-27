


# Installation docker

  für 64bit-Version verwende debian-Anleitung https://docs.docker.com/engine/install/debian/

## erlauben für non-root
   https://docs.docker.com/engine/install/linux-postinstall/


# fresh containers

  https://stackoverflow.com/questions/32612650/how-to-get-docker-compose-to-always-re-create-containers-from-fresh-images

 docker compose down
 docker compose pull
 docker compose up -d --force-recreate
 # scheint aber nach reboot nicht automatisch neu zu starten
 # vielleicht nochmal down und dann up -d

# Problem mit dbus.pid -> gelöst mit eigenem Dockerfile-nodered

  docker compose exec nodered rm /run/dbus/dbus.pid
  # docker compose exec nodered systemctl restart dbus
  docker compose restart nodered

https://github.com/ct-Open-Source/ct-Smart-Home/issues/73


# WZ-Lampen zu Gruppe hinzufügen

mosquitto_pub -h dot4 -t zigbee2mqtt/bridge/request/group/members/add -m '{"group": "16387", "device": "WZ1"}'
mosquitto_pub -h dot4 -t zigbee2mqtt/bridge/request/group/members/add -m '{"group": "16387", "device": "WZ2"}'
mosquitto_pub -h dot4 -t zigbee2mqtt/bridge/request/group/members/add -m '{"group": "16387", "device": "WZ3"}'
mosquitto_pub -h dot4 -t zigbee2mqtt/bridge/request/group/members/add -m '{"group": "16387", "device": "WZ4"}'
mosquitto_pub -h dot4 -t zigbee2mqtt/bridge/request/group/members/add -m '{"group": "16387", "device": "WZ5"}'
mosquitto_pub -h dot4 -t zigbee2mqtt/bridge/request/group/members/add -m '{"group": "16387", "device": "WZ6"}'
mosquitto_pub -h dot4 -t zigbee2mqtt/bridge/request/group/members/add -m '{"group": "16387", "device": "WZ7"}'
mosquitto_pub -h dot4 -t zigbee2mqtt/bridge/request/group/members/add -m '{"group": "16387", "device": "WZ8"}'


# 2024-12-10 Konfigurationsänderung zigbee2mqtt
debug auskommentiert
transmit-power 20 (scheint aber nichts zu bewirken)


# 2024-12-10 Adapter firmware aktualisieren

CC1352P2_CC2652P_launchpad_coordinator_20240710.hex 

... transmitpower wird trotzdem nicht besser (erreichbarkeit von geräten im DG ist null, außer für das bitron-ding)


# Osram-Switch senden per default Befehle an Gruppe Null, aqara schalt-stecker reagiert darauf. Um das zu beheben, dummy-Gruppe erzeugen. Insgesamt scheint das so zu funktionieren: bind macht, an welche gruppen-ID ein Taster was schickt.
Gruppenzugehörigkeit macht, welches Gerät darauf hört.

mosquitto_pub -t zigbee2mqtt/bridge/request/group/add -m '{"id":1111,"friendly_name":"dummy_gruppe"}'

mosquitto_pub -t zigbee2mqtt/bridge/request/device/bind -m '{"from": "rauf-runter/weiss", "to": "dummy_gruppe"}'

mosquitto_pub -t zigbee2mqtt/bridge/request/device/bind -m '{"from": "rauf-runter/blau", "to": "dummy_gruppe"}'

mosquitto_pub -t zigbee2mqtt/bridge/request/device/bind -m '{"from": "rauf-runter/blau1", "to": "dummy_gruppe"}'

mosquitto_pub -t zigbee2mqtt/bridge/request/device/bind -m '{"from": "rauf-runter/blau2", "to": "dummy_gruppe"}'

mosquitto_pub -t zigbee2mqtt/bridge/request/device/bind -m '{"from": "rauf-runter/blau3", "to": "dummy_gruppe"}'

... dies könnte man ja auch nutzen, und statt eines komplexen nodered programms die taster direkt mit gruppen an die steckdosen binden


# 2026-11-08 Osram-Switch: bind gilt nur für Endpoint 1 (Taste oben)

Problem: rauf-runter/weiss, Taste unten -> WZ-Lampen (Gruppe 16387 "WZ alle") gingen aus.

Ursache: Der Switch Mini hat pro Taste einen eigenen Endpoint: 1 = oben, 2 = unten, 3 = Mitte.
Ein bind ohne Endpoint-Angabe (wie oben) bindet nur Endpoint 1. Unten/Mitte blieben ungebunden.
Erkennbar im Log: Aktionen ohne "action_group":1111.
Warum genau weiss die WZ-Lampen geschaltet hat, ist unklar (schwarz, ebenfalls ungebunden, tut es nicht).
Vermutlich eine alte Direkt-Bindung im Taster selbst, die z2m nicht sieht.

Lösung: alle drei Endpoints an dummy_gruppe binden (zigbee2mqtt 2.x Syntax mit from_endpoint):

mosquitto_pub -t zigbee2mqtt/bridge/request/device/bind -m '{"from":"rauf-runter/weiss","from_endpoint":2,"to":"dummy_gruppe","clusters":["genOnOff","genLevelCtrl"]}'

Skript dafür: ~pi/mod-lightify.py (fragt pro Taster nach Tastendruck, Taster schläft sonst -> Timeout)

./mod-lightify.py rauf-runter/blau1 rauf-runter/schwarz

Stand 2026-11-08: weiss, blau2, blau3 ok. blau1 Timeout, schwarz noch nicht gebunden.

Außerdem: Frontend auf windfront umgestellt (configuration.yaml: frontend.package: zigbee2mqtt-windfront),
weil das alte Frontend eine leere Geräteliste zeigte.
