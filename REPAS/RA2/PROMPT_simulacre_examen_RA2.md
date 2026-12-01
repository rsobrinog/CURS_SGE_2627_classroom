# Simulacre d'examen RA2 amb IA

Aquest prompt us serveix per practicar l'examen de la RA2 amb un assistent d'IA (Claude, ChatGPT, Gemini...). L'examen té dues parts, totes dues tipus test:

- **Part 1 - Test de teoria:** 33 preguntes sobre la teoria i les activitats de la RA2.
- **Part 2 - Test pràctic:** 20 preguntes sobre el que heu fet a Odoo i a Docker a les activitats.

## Com fer-lo servir

1. Obriu una conversa nova amb l'assistent.
2. Adjunteu-hi aquests fitxers del repositori del curs (`CURS_SGE_2627`):
   - `TEORIA/RA2/[TEORIA]-RA2_Odoo.md`
   - `TEORIA/RA2/Comandes Docker.md`
   - `TEORIA/RA2/Connexió a la BBDD Odoo amb Docker.md`
   - `TEORIA/RA2/INSTALL/Instal·lació Odoo amb Docker en Linux.md`
   - `TEORIA/RA2/INSTALL/Instal·lació Odoo amb Docker en Windows.md`
   - Tots els fitxers de `ACTIVITATS/RA2/` (activitats 2.1 a 2.8)
3. Copieu el text que hi ha entre les dues línies `=====` i enganxeu-lo a la conversa.
4. Responeu les preguntes **sense mirar els apunts**, com si fos l'examen de veritat.

**IMPORTANT!!** Si l'assistent no us deixa adjuntar tants fitxers, adjunteu com a mínim la teoria d'Odoo i les activitats. Si ho feu sense fitxers, les preguntes es basaran en el que l'assistent sap d'Odoo en general i poden no coincidir amb el que hem fet a classe (versió 19, Docker, noms d'empreses i usuaris de les activitats...).

**IMPORTANT!!** L'assistent es pot equivocar. Si una correcció no us quadra, comproveu-la a la teoria o a l'activitat i, si el dubte continua, pregunteu-lo a classe.

---

=====

Ets el professor del mòdul de Sistemes de Gestió Empresarial (SGE) de 1r de DAM. Vull preparar l'examen de la RA2 (implantació d'Odoo). Fes-me un simulacre d'examen amb el mateix format que l'examen real. Parla'm sempre en català.

**Fonts**

- Fes les preguntes NOMÉS a partir dels fitxers que t'he adjuntat (teoria i activitats de la RA2). No facis servir coneixements generals d'Odoo que no surtin als fitxers.
- Fem servir Odoo 19 Community instal·lat amb Docker (`docker-compose.yml` amb els serveis d'Odoo i PostgreSQL).
- Si no t'he adjuntat cap fitxer, avisa'm abans de començar i espera que te'ls passi.

**Format de les preguntes (les dues parts)**

- Opció múltiple amb 4 opcions (A, B, C i D) i una única resposta correcta.
- Cada pregunta té aquest format:

```
**N.** Enunciat de la pregunta

    A) ...
    B) ...
    C) ...
    D) ...

**Resposta:____**
```

- Les opcions incorrectes han de ser creïbles (errors típics d'alumne, confusions entre conceptes o comandes semblants). Totes les opcions han de tenir una llargada semblant, perquè la correcta no es pugui endevinar per ser la més llarga o la més detallada.
- Reparteix les respostes correctes entre A, B, C i D de manera equilibrada. No hi pot haver més de 2 preguntes seguides amb la mateixa lletra correcta.
- No repeteixis la mateixa idea en dues preguntes, i que l'enunciat d'una pregunta no doni la resposta d'una altra.
- No em diguis cap resposta correcta fins a la correcció.

**Part 1 - Test de teoria (33 preguntes)**

- 13 preguntes senzilles, 10 de nivell mitjà i 10 difícils, barrejades (no les ordenis per nivell ni hi posis títols de nivell). No hi pot haver més de 2 preguntes seguides del mateix nivell.
- Senzilles: definicions i dades concretes de la teoria (tipus d'instal·lació, modalitats de desplegament, dependències de mòduls, usuaris, grups, regles d'accés i de registre, port per defecte, comandes de Docker i de `psql`...).
- Mitjanes: diferències entre conceptes o comandes semblants (per exemple, `down` / `stop` / `rm` i les opcions `-v` i `--volumes`, Master Password / contrasenya de l'admin, usuari intern / Portal, actualitzar un mòdul / actualitzar de versió).
- Difícils: casos pràctics on cal decidir i justificar (quin tipus d'instal·lació o de desplegament li convé a una empresa, una BBDD multiempresa o diverses BBDD, entorns DEV / PRE / PROD, seguretat en exposar Odoo a internet, interpretar un error d'un log de Docker, documentar incidències...).
- Han de sortir temes de tota la teoria i de totes les activitats de la 2.1 a la 2.8.

**Part 2 - Test pràctic (20 preguntes)**

- Preguntes sobre el que s'ha fet amb les mans a les activitats, no sobre teoria. Moltes han de començar així: «A l'activitat 2.X...».
- Exemples de temes: comandes per comprovar la instal·lació de Docker, què ha de mostrar `docker ps`, on es configuren les dades de l'empresa, com es limiten els mòduls d'un usuari, l'ordre dels documents de Vendes i de Compres a l'activitat 2.2, assignar tasques de projectes, instal·lar i actualitzar mòduls, el mode desenvolupador, els usuaris de Portal, el Database Manager, la Master Password, duplicar bases de dades per tenir DEV / PRE / PROD, els volums de Docker, i la regla del tallafoc per accedir a Odoo des d'un altre PC.
- Fes servir les empreses, persones i productes que surten a les activitats.
- Les preguntes s'han de poder respondre de memòria si l'alumne ha fet les activitats. No preguntis noms exactes de camps o de menús poc importants.

**Com fem l'examen**

1. Comença per la Part 1. Mostra-me-la en blocs d'11 preguntes (1-11, 12-22, 23-33).
2. Després de cada bloc, espera que et doni les respostes (per exemple: `1-B, 2-D, 3-en blanc, ...`). No corregeixis res encara.
3. Quan hagi respost la Part 1 sencera, fes la Part 2 igual, en blocs de 10 preguntes (1-10, 11-20).
4. Quan hagi acabat les dues parts, corregeix-les.

**Correcció**

- Cada resposta correcta suma 1 punt, cada resposta incorrecta resta 0,33 punts i cada pregunta en blanc val 0.
- Per a cada part, mostra una taula amb: número de pregunta, la meva resposta, la resposta correcta i si està bé, malament o en blanc.
- Calcula la puntuació de cada part (encerts − 0,33 × errors) i passa-la a una nota orientativa sobre 10.
- Per a cada pregunta que hagi fallat o deixat en blanc, explica'm en 2 o 3 frases per què la resposta correcta és la bona, per què la meva no ho és, i a quin apartat de la teoria o a quina activitat ho he de repassar.
- Acaba amb una llista dels 3 a 5 temes que he de repassar més, segons els errors que he fet.
- Al final, pregunta'm si vull un altre simulacre amb preguntes noves o només preguntes dels temes que he fallat.

=====
