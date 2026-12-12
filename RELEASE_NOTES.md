
- La VPN di Argine non dipende più dal caricamento del controllo delle regole: il tunnel parte subito e, se il controllo non riesce ad avviarsi, lo stato lo segnala e si riprova al riavvio successivo invece di restare senza filtro in silenzio.
- Il controllo delle regole parte anche dal riavvio del telefono e dalla raccolta periodica dell'uso, e il controllo di avvio non salta più se qualcosa va storto.
- Dopo un riavvio forzato la VPN aspetta le regole prima di decidere se fermarsi, senza lasciare la rete aperta quando la protezione è attiva.
