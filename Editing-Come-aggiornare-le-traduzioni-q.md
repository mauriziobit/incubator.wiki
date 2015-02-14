## Preparazione

Connessione al container via `ssh`:

```bash

$ ssh <id del container>@<server>

```

Spostati nella directory del progetto:

```bash
$ cd www/ux/projects/web/dominio.it/
```

Attivare il virtualenv:

```bash

$ . venv/bin/activate

```

```bash

$ cd project

```

## Esecuzione

Conclusa la preparazione **questo è l'unico passo da ripetere** ogni volta che vorrai vedere sul sito le modifiche effettuate:

```bash

$ . ./makemessages.sh && touch ../uwsgi.pid 

```

Come risultato vedrai una lunga serie di file che inizia e finisce come l'esempio qui sotto:

```bash

examining files with the extensions: .html and .txt
ignoring file urls.pyc in .

[... lunga lista di file ..]

processing file tree.html in ./theme/templates/pages/menus
processing locale it
processing locale en

```

Ora il sito è aggiornato con i nuovi testi tradotti.
