


# Installation docker

  für 64bit-Version verwende debian-Anleitung https://docs.docker.com/engine/install/debian/

## erlauben für non-root
   https://docs.docker.com/engine/install/linux-postinstall/


# fresh containers

  https://stackoverflow.com/questions/32612650/how-to-get-docker-compose-to-always-re-create-containers-from-fresh-images

 docker compose down
 docker compose pull
 docker compose up -d --force-recreate

# Problem mit dbus.pid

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
