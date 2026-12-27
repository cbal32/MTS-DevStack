# MTS DevStack

Τοπικό περιβάλλον ανάπτυξης για **Windows x64**, με Dashboard στα ελληνικά και στα αγγλικά. Δημιούργησε και διαχειρίσου PHP και Laravel sites, εγκατέστησε WordPress ή Joomla και έλεγξε τις σελίδες σου από κινητό με QR.

## Έκδοση 1.0.0

| Τι χρειάζεσαι | Λήψη |
|---|---|
| Νέα εγκατάσταση | [Πλήρες πακέτο για Windows x64](https://github.com/cbal32/MTS-DevStack/releases/download/v1.0.0/MTS-DevStack-1.0.0.zip) |
| Αναβάθμιση υπάρχουσας 0.9.7 | [Update από 0.9.7](https://github.com/cbal32/MTS-DevStack/releases/download/v1.0.0/MTS-DevStack-1.0.0-Update.zip) |
| Οδηγίες και επαναφορά | [Οδηγός στα ελληνικά](QUICKSTART-GR.md) |
| Έλεγχος λήψης | [SHA-256](https://github.com/cbal32/MTS-DevStack/releases/download/v1.0.0/MTS-DevStack-1.0.0-SHA256SUMS.txt) |

Τα πακέτα εγκατάστασης βρίσκονται στα **Assets** της [έκδοσης v1.0.0](https://github.com/cbal32/MTS-DevStack/releases/tag/v1.0.0). Το αυτόματο αρχείο Source code του GitHub περιέχει την τεκμηρίωση του αποθετηρίου.

### Πρώτη εκκίνηση

1. Βεβαιώσου ότι έχεις το [Microsoft Visual C++ Redistributable x64](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170) και τουλάχιστον 3 GB ελεύθερα.
2. Αποσυμπίεσε το πλήρες ZIP σε νέο, εγγράψιμο φάκελο με σύντομη διαδρομή. Εκτέλεσε το **START.bat**.
3. Όταν ανοίξει το [Dashboard](http://127.0.0.1:18800/), δοκίμασε τα demo στα Virtual Hosts. Εκτέλεσε **CHECK.bat** για επαλήθευση.

### Αναβάθμιση από 0.9.7

Ολοκλήρωσε τις εργασίες σου, εκτέλεσε **STOP.bat** και κράτησε ιδιωτικό αντίγραφο ολόκληρης της εγκατάστασης. Αποσυμπίεσε το Update δίπλα στο υπάρχον **START.bat** και εκτέλεσε το **APPLY-1.0.0.bat**. Μετά την επιτυχία εκτέλεσε **START.bat**, ανανέωσε με **Ctrl+F5** και εκτέλεσε **CHECK.bat**.

### Τι περιλαμβάνει

- Nginx, PHP 8.3–8.6, MySQL, phpMyAdmin, Composer και Node.js με npm.
- Πακέτα WordPress, Joomla και Laravel για εγκατάσταση εκτός σύνδεσης. Το προαιρετικό Redis απαιτεί WSL 2 με διανομή Linux.
- Διαχείριση έργων, βάσεων και εκδόσεων PHP, τοπικό HTTPS και προεπισκόπηση μέσω QR.
- Κοινή χρήση ενός site για 1 έως 168 ώρες. Η πρόσβαση παραμένει κλειστή μέχρι να την ενεργοποιήσεις.

Η προεπισκόπηση στο ίδιο δίκτυο χρησιμοποιεί HTTP. Επίλεξε έμπιστο Wi-Fi και δοκιμαστικά δεδομένα. Η επιλογή **Εκτός σπιτιού** χρησιμοποιεί [Cloudflare Quick Tunnel](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/) με HTTPS και κωδικό μέσω email. Η Cloudflare επεξεργάζεται το email και την κίνηση του συγκεκριμένου site. Φύλαξε τον πλήρη σύνδεσμο πριν φύγεις και κράτησε τον υπολογιστή συνδεδεμένο χωρίς αναστολή λειτουργίας.

Το DevStack προορίζεται για ανάπτυξη και δοκιμές. Κράτησε ιδιωτικά τον φάκελο εργασίας, τις βάσεις, τα αρχεία `.env` και τα αντίγραφα ασφαλείας σου.

[Στοιχεία τρίτων και άδειες](THIRD-PARTY.md)
