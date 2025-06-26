# Compchem-fileprocessor

Compchem file processor je aplikacny server ktory ma byt volany z datoveho repozitara compchem ktory je postaveny pomocou invenio frameworku

Server spusta spracovanie suborov ulozenych v compchem na zaklade konfiguracie ktora sa da definovat, napriklad:
```json
workflows:
  - name: count-words
    filetype: text/plain
    processing-templates:
      - name: count-words-template
        template: count-words

```

workflows sekcia konfiguracie je zoznam kde by sa nejaky nazov workflow mal mapovat zatial presne na jeden filetype/mimetype. Nasledne je nutne definovat aspon 1 processing template pre dany mapping, tento template by mal odkazovat na WorkflowTemplate CRD ktore pouziva Argo workflows. Kazdy processing-template definuje inu transformaciu. Napriklad pre text by som mohol mat ako v priklade spocitaj slova a napriklad zhrn obsah textu - toto by vo vysledku vytvorilo vramci workflow dve oddelene vetvy, obrazok ako by to vyzeralo v argo workflows:
![image](https://github.com/user-attachments/assets/e41af3d9-1e6c-4370-a2f4-89295bf36103)

Je to mozne lahko prisposobit staci zmenit JSON ktory sa vygeneruje, neskor planujem nakonci pridat krok ktory deregistruje API kluce daneho workflow, o tomto bude popis nizsie.


Momentalne su implementovane a odtestovane nasledne endpointy

![image](https://github.com/user-attachments/assets/4d7f5838-ee24-4fc9-ab1d-8324bcd2dc8b)
Prvy endpoint POST berie body napriklad:
```json
{
	"recordId": "ew6jd-p8175",
	"files": [{
			"fileName": "test-cats.txt",
			"mimetype": "text/plain"
	}]
}
```

* Volanie vracia 400 pokial subory nemaju zhodny mimetype
* Volanie zlyha s 500 pokial nie je mozne najst ziadnu konfiguraciu na spracovanie mimetype
* Volanie vrati 201 ak existuje pre dany mimetype mapping na workflow. Pri tomto volanie sa zaregistruje zaznam o workflow a ake subory bude spracovavat do databaze

Ukazka toho ako vramci argo potom vyzera tento workflow:
![image](https://github.com/user-attachments/assets/2616ed8d-c401-4f69-a2cf-50364ba97f6b)


workflow je identifikovany 3 atributmi - meno workflow (z konfigurace), id zaznamu (recordId) a sekvencne cislo (oznacuje o kolky workflow pre recordId ide)

Dovod preco ukladam informacie o workflows a ich suboroch je pretoze argo mi dovoli lahko najst workflow specifickeho mena, ale nedovoli najst workflow pre specificky record a subor. Premyslal som nad implementaciou cez labels workflow, kde by som ako label dal zoznam vsetkych suborov ktore workflow spracovava. Ale argo to prehladava cez nejaky full text search alebo like operator takze som sa obaval, ze tento pristup by neskaloval kedze pri odpovedi na toto query by musel najprv runnut like query na meno podla ID zaznamu a nasledne dalsie like query na labels. 

Druhy endpoint na listovanie workflows pre specificky recordId:
GET /workflows/{recordId}/list
Tu je nutne zadat id zaznamu a k tomu sa da hybat po strankach + filtrovat na zaklade stavu workflow.

Spravi to request s filtrami do argo a vracia overview workflows ktore vyhovuju kriteriam.
Priklad odpovede co vracia fileprocessor:
```json
{
	"items": [
		{
			"status": {
				"phase": "Succeeded",
				"startedAt": "2025-05-24T15:15:41Z",
				"finishedAt": "2025-05-24T15:16:11Z",
				"progress": "3/3"
			},
			"metadata": {
				"name": "count-words-ew6jd-p8175-9"
			}
		},
		{
			"status": {
				"phase": "Succeeded",
				"startedAt": "2025-05-24T15:14:05Z",
				"finishedAt": "2025-05-24T15:16:11Z",
				"progress": "3/3"
			},
			"metadata": {
				"name": "count-words-ew6jd-p8175-8"
			}
		}
	],
	"metadata": {
		"continue": "2"
	}
}
```
metadata.continue je informacia o pagingu, je to format ktory pouziva argo workflows

posledny endpoint ktory sluzi na detailny pohlad na workflow, znovu je to iba query do argo na presne meno a nasledne vramci fileprocessoru su primappovane vsetky subory.

GET /workflows/{workflowName}/detail

priklad odpovede z fileprocessoru:
```json
{
	"workflow": {
		"status": {
			"phase": "Succeeded",
			"startedAt": "2025-05-24T15:14:05Z",
			"finishedAt": "2025-05-24T15:16:11Z",
			"progress": "3/3"
		},
		"metadata": {
			"name": "count-words-ew6jd-p8175-8"
		}
	},
	"files": [
		"test-cats.txt"
	]
}
```

Tieto dva endpointy by mali sluzit na to aby sme vedeli mat fine grained kontrolu nad workflows pre specifcky zaznam, teda UI by pouzivalo nejaky takyto flow:

1. Zavola invenio rdm endpoint ktory vrati specificky recordId
2. Endpoint vrati metadata + zoznam suborov
3. FE ma nejaky komponent kde sa detailne pozrieme na subory, mozno nejaky dialog
4. Pri otvoreni zavolame invenio rdm endpoint ktory prevola compchem file processor a dostane momentalne beziace workflows pre ten record (pripadne to vieme vyfiltrovat cez status workflow a ponuknut nejaky view kde su rozdelene podla statusu)
Nasledne su 2 moznosti na design:
5.a uzivatel klikne na specificky workflow pomocou coho zavolame dalsi fetch ktory vola compchem a ten vola fileprocessor, to nam vrati ake subory su spracovane v tom workflow mozme ich napriklad highlightnut
5.b opacne od 5.a mozme vyfiltrovat workflows podla mena suboru a zvyraznit tie a tym uzivatelovi ukazeme ktore workflows pracuju nad danym suborom alebo mnozinou suborov

Na strane compchem sa daju pridavat endpointy na flask server na ktorom je to postavene, toto je iba nejaka POC ukazka ako to napriklad ide spravit:
```python
+    @request_view_args
+    @response_handler()
+    def process_workflow(self):
+        """Process files workflow endpoint.
+
+        Expected JSON payload (optional):
+        {
+            "file_keys": ["file1.pdf", "file2.csv"]  # Optional, process all if not provided
+        }
+        """
+        from flask import current_app
+        from invenio_records_resources.services.errors import PermissionDeniedError
+
+        print("workflow endpoint called", file=sys.stderr)
+        pid_value = resource_requestctx.view_args["pid_value"]
+
+        try:
+            data = resource_requestctx.data or {}
+            file_keys = data.get('file_keys', None)
+
+            if file_keys is not None and not isinstance(file_keys, list):
+                return {
+                    'status': 'error',
+                    'message': 'file_keys must be a list of strings'
+                }, 400
+
+            current_app.logger.info(
+                f"Processing workflow for record {pid_value} "
+                f"with files: {file_keys if file_keys else 'all'}"
+            )
+
+            result = self.service.process_files(
+                identity=g.identity,
+                id_=pid_value,
+                file_keys=file_keys
+            )
+
+            if result['status'] == 'success':
+                status_code = 200
+            elif result['status'] == 'failed':
+                status_code = 400
+            else:  # error
+                status_code = 500
+
+            return result, status_code
+
+        except PermissionDeniedError:
+            return {
+                'status': 'error',
+                'message': 'Permission denied - you do not have access to this record'
+            }, 403
+        except Exception as e:
+            current_app.logger.error(
+                f"Unexpected error processing workflow for record {pid_value}: {str(e)}",
+                exc_info=True
+            )
+            return {
+                'status': 'error',
+                'message': 'Internal server error',
+                'error': str(e) if current_app.debug else 'An error occurred'
+            }, 500
```

Tymto sposobom planujem pridat vsetky compchem_fileprocessor endpointy aby komunikovalo UI iba s compchem a riesilo autentizaciu a autorizaciu. Potom mozeme zabezpecit compchem_fileprocessor cez API key a jednoducho ho vydat compchemu cim vyriesime a zachovame access control politiku ktora bude nastavena v invenio rdm.

Dalsi bod co sa tyka security je autentizacia workflows do datoveho repozitara, potrebuju stahovat a uploadovat subory. Plan je toto tiez spravit cez compchem pretoze potom bude zachovany access control v compchem. Nutne je ale vymysliet sposob ako by sa workflow docasne mohol autentizovat ako nejaky specificky uzivatel. Navrhol som predbezne na to nieco taketo:
![workflow_context_lifecycle](https://github.com/user-attachments/assets/3716ae00-81f9-46cd-a75b-accd5539d103)

workflow context je objekt ktory identifikuje uzivatela a workflow, bolo by mozne pouzit napriklad RSA kluce. Pri zacati workflow: compchem posle fileprocessoru ziadost kde je nejake user id a ziadost o workflow. Fileprocessor vygeneruje key pair posle public key naspat compchemu ktory si ho ulozi do nejakej tabulky kde bude mat user_id, workflow_name, public_key a mozno nejaky upper limit platnosti (validUntil). Pri citani suborov potom workflow posle fileprocessoru request ktory dohlada private key k danemu workflow podpise request na citanie suboru a posle ho do compchem kde sa overi podpis ktorym fileprocessor podpisal workflow_name a user_id cim by sa malo zarucit autenticita ziadosti o stiahnutie/zapis suboru.

Po skonceni workflow bude na konci step ktory definujeme ako workflowtemplate a jednoducho zavola do fileprocessoru ktory poziada o zneplatnenie paru klucov.

Jeden security risk ktory ma napada je mozno nejaky spoofing initial registracie, ktory by sa mohol stat ak by bola spoofed odpoved ktoru fileprocessor da pri registracii cim by compchem zaregistroval pre workflow nejaky cudzi public key. To by ale asi nemal byt problem ak bude mat compchem a compchem fileprocessor medzi sebou nejaky API kluc napriklad.

Dalsi security risk moze byt mozno vydavanie sa za workflow a tym si registrovat kluce do fileprocessoru, nie som si uplne isty tymto ako by sa to dalo zneuzit, ale je to asi jednoduche vyriesit tym, ze pri starte workflow tiez dostane nejaky secret ktory bude zdielat s fileprocessorom a ten musi pouzit na API cally.

Dalsie body ktory este niesu vyriesene:
1. Streamovanie logo z workflows na UI - FE uz bude mat z endpointov vsetko info o tom ako najst logy, ale chyba nejake zabezpecenie SSE endpointu z ktoreho sa budu dat z argo logy ziskat.
2. Implementacia endpointov na strane compchemu - je nutne pridat tie volania ktore ma fileprocessor sem aby UI mohlo volat endpointy compchemu a nie fileprocessoru
3. Momentalne sa workflows spustaju mechanizmom fire and forget, toto je z toho dovodu ze som chcel zanechat transakcne spravanie a keby spravim BEGIN -> call argo -> COMMIT vznikali by mi stratene workflows ktore niesu vobec zaregistrovane vo fileprocessore pokial by volanie do argo bolo uspesne ale COMMIT nie. Takze momentalne to vyzera tak, ze sa deje BEGIN -> COMMIT -> (async call argo). Toto tie nie je idealne pretoze sa moze stat, ze argo nezoberie workflow ale metadata su zaregistrovane, ale je to mensi problem ako opacna situacia pretoze tu sa da jednoducho zobrazit informacia o tom, ze nebol uspesne spusteny. Bolo by fajn keby sa to deje naprilkad cez transactional outbox - metadata sa vo fileprocessore zapisu a nejaky worker precita workflow outbox a pokusi sa ho submitnut. Nasledne updatuje metadata o tom ci workflow bol uspesne spusteny alebo sa mu to nepodari z nejakeho dovodu napriklad zla definicia a tak dalej.
4. Validacia workflows sekcie pri starte api serveru, hodilo by sa este pridat validaciu ktora zaruci, ze cluster ma nakonfigurovane CRDs pre templaty
5. Liveness endpoint chyba
6. Asi bude neskor potreba pridat helm chart
7. Zabezpecenie argo workflows
8. Pridat CI cez github actions a pridat makefile na zlepsenie dev experience
9. Pracovat na UI integracii novych endpointov a pridat UI komponenty na kontrolu nad workflows

