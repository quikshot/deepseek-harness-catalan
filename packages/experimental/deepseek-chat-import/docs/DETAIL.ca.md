Importa els xats que has exportat de chat.deepseek.com a un espai de treball i continua parlant amb ells.

Activa el connector a Connectors → Més (experimental) i fes clic a la fletxa de càrrega del costat de Sessió nova, tria el fitxer `deepseek_data-*.zip` i l'espai de treball que ha de rebre els xats, i prem Importa. El diàleg mostra la càrrega i, després, quants xats s'han importat.

Cada xat exportat es converteix en una sessió: la branca que estaves visualitzant, el títol i les hores originals, el raonament, les cerques web i les targetes de pàgines, i les imatges. Les respostes retirades, fallades o contestades per una plantilla apareixen com una fila d'error i queden fora del context del model; els xats de les preguntes dels quals totes s'han retirat se salten.

La importació només necessita fitxers ZIP i funciona per al propietari: un convidat compartit no veu el botó. Una importació escriu com a màxim `maxSessions` xats (1000 per defecte), accepta com a màxim `maxUploadBytes` (512 MiB) i com a màxim `maxEntryBytes` (256 MiB) per entrada de l'arxiu, i retalla els títols a `maxTitleBytes` (80). Importar el mateix fitxer dues vegades crea una segona còpia a l'espai de treball de cada xat.

El README del paquet cobreix els motius de fallada, el mapatge d'esdeveniments i les limitacions conegudes.
