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

workflow je identifikovany 3 atributmi - meno workflow (z konfigurace), id zaznamu (recordId) a sekvencne cislo (oznacuje o kolky workflow pre recordId ide)

jediny dovod preco je nutne mat ulozene informacie o tych workflows a suboroch je pretoze Argo workflows by nam dovolilo najst velmi jednoducho workflows pre dany recordId. Ale bol by velky problem zistit nad akymi subormi dany workflow bezi. Bolo by mozne ako label workflow pridat kazde meno suboru do jedneho label a potom filtrovat podla labelov ale tento pristup je dost neprehladny a ide o nejake like query ktore by mozno prestalo skalovat ak by sme ho takto zneuzili.

Druhy endpoint na listovanie workflows pre specificky recordId:
GET /workflows/{recordId}/list
Tu je nutne zadat id zaznamu a k tomu sa da hybat po strankach + filtrovat na zaklade stavu workflow.

Spravit to request s filtrami do argo a vracia overview workflows ktore vyhovuju kriteriam.
Priklad response:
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

posledny endpoint ktory sluzi na detailny pohlad na workflow
GET /workflows/{workflowName}/detail

priklad odpoveded:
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
