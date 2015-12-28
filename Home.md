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

## obbligatorio

## lunghezza_min

## lunghezza_max

## valore_min

## valore_max

