# PHP_VALIDATE

Una semplice libreria per la validazione sicura dei dati in PHP.

Questo è un esempio veloce di utilizzo:

`<?php`

`$errore="";`

`require_once('php_validate.php');`

`$cap=valida_input( array(`

    `"origine"=>"post",`

    `"campo"=>"cap",`

    `"etichetta"=>"CAP",`

    `"tipo"=>"naturale",`

    `"obbligatorio"=>"si",`

    `"lunghezza_min"=>"5",`

    `"lunghezza_max"=>"5",`

    `"valore_min"=>"",`

    `"valore_max"=>""`

    `), $errore);`

`if ($errore!="") {`

    `print $cap;`

`} else {`

    `print $errore;`

`}`

`?>`

Spiegamo ora il significato dei vari parametri.

## origine
Questo parametro indica da dove deve essere letta la variabile di input. Può assumere esclusivamente i valori **post**, **get**, **session** e **cookie**. Questo parametro è **obbligatorio**.

## campo
Questo parametro contiene il nome della variabile passata con il metodo indicato con il parametro **origine**. Questo parametro è **obbligatorio**.

## etichetta
Questo parametro contiene la label associata alla variabile indicata nel parametro **campo** ed è utilizzata nei messaggi di errore. Questo parametro è **facoltativo**: qualora non fosse indicato verrà utilizzato il valore del parametro **campo** come label.

## tipo
Questo parametro indica come deve essere validato e sanitizzato il valore contenuto nella variabile indicata dal parametro **campo**. Questo parametro è **obbligatorio** e può assumere diversi valori:

**numero** - validato e sanitizzato come float (secondo le funzioni standard del PHP);

**intero** - validato e sanitizzato come intero (secondo le funzioni standard del PHP);

**naturale** - validato per contenere esclusivamente numeri (tramite espressione regolare) e sanitizzato come intero (secondo la funzione standard del PHP);

**lista_naturali** - validato per contenere esclusivamente numeri separati dal carattere | (tramite espressione regolare) e sanitizzato come stringa (secondo la funzione standard del PHP);

**lettere** - validato per contenere esclusivamente lettere (tramite espressione regolare) e sanitizzato come stringa (secondo la funzione standard del PHP);

**alfanumerico** - validato per contenere esclusivamente lettere e numeri (tramite espressione regolare) e sanitizzato come stringa (secondo la funzione standard del PHP);

**parole** - validato per contenere esclusivamente lettere, numeri e spazi (tramite espressione regolare) e sanitizzato come stringa (secondo la funzione standard del PHP);

**data** - validato per contenere date nel formato (xx)xx/xx/xx(xx) e sanitizzato come stringa (secondo la funzione standard del PHP). Non viene effettuato alcun controllo sulla validità della data;

**dataora** - validato per contenere date nel formato (xx)xx/xx/xx(xx) xx:xx e sanitizzato come stringa (secondo la funzione standard del PHP). Non viene effettuato alcun controllo sulla validità della data;

**stringa** - validato e sanitizzato come stringa (secondo la funzione standard del PHP);

**email** - validato e sanitizzato come email (secondo la funzione standard del PHP);

**url** - validato e sanitizzato come url (secondo la funzione standard del PHP);

**cf** - validato come alfanumerico (mediante espressione regolare) e sanitizzato come stringa (secondo la funzione standard del PHP). Viene effettuata la verifica della lunghezza e del codice di controllo del codice fiscale;

**piva** - validato come alfanumerico (mediante espressione regolare) e sanitizzato come stringa (secondo la funzione standard del PHP). Viene effettuata la verifica della lunghezza e del codice di controllo della partita iva;

**cf_piva** - validato come alfanumerico (mediante espressione regolare) e sanitizzato come stringa (secondo la funzione standard del PHP). Viene effettuata la verifica della lunghezza e del codice di controllo del codice fiscale o della partita iva;

**raw** - non validato e sanitizzato come "UNSAFE_RAW" (secondo la funzione standard del PHP); 

## obbligatorio
Questo parametro indica se il campo può essere nullo o meno. Questo parametro è **facoltativo**: se non viene indicato di default il valore è non obbligatoro.

## lunghezza_min
Questo parametro indica il numero minimo di caratteri che il valore passato deve avere. Questo parametro è **facoltativo**.

## lunghezza_max
Questo parametro indica il numero massimo di caratteri che il valore passato deve avere. Questo parametro è **facoltativo**.

## valore_min
Questo parametro, da utilizzare esclusivamente con valori numerici, indica il minimo valore che il valore passato può assumere. Questo parametro è **facoltativo**.

## valore_max
Questo parametro, da utilizzare esclusivamente con valori numerici, indica il massimo valore che il valore passato può assumere. Questo parametro è **facoltativo**.