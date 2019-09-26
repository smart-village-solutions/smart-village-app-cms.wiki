Der CMS Service greift direkt auf die GraphQL-API des Main Servers zu. Alles Lese und Schreib Operationen verlaufen direkt über die API.

Als Login-Daten werden die User-Accounts verwendet, die im MainServer hinterlegt sind.
![CMS Login](https://raw.githubusercontent.com/ikuseiGmbH/smart-village-app/master/wiki_src/cms-login.png)

Nach dem Login werden die verfügbaren Ressourcen in der Seitenleiste angezeigt. Die Rechte, wer welche Ressourcen verwalten darf, können vom Administrator im MainAppServer verwaltete werden.
![CMS Dashboard](https://raw.githubusercontent.com/ikuseiGmbH/smart-village-app/master/wiki_src/cms-dashboard.png)

Innerhalb einer Resource können nur selbst erstellte Einträge gesehen und bearbeitet werden. Wenn man sich mit dem Account eines externen Datenlieferanten anmeldet, können die Daten dieses Lieferanten eingesehen und direkt bearbeitet werden
![CMS Resource](https://raw.githubusercontent.com/ikuseiGmbH/smart-village-app/master/wiki_src/cms-resource.png)