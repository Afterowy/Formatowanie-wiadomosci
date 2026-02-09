Przykłady formatowania wiadomości w Afterowych pluginach.
<br />WAŻNE! Nie każdy plugin na to pozwala. 
<br />Staram się aby dodać takie formatowanie do KAŻDEGO pluginu. Na dzień dzisiejszy (09.02.2026) jest to w fazie ALPHA.
<br />Jeśli któryś plugin korzysta z takiego formatowania zwykle jest o tym informacja w pliku messages.yml lub innym pliku.

### Przykład formatowania
```yaml
example:
  chat: "&aPrzykładowa wiadomość na czacie"
  actionbar: "&cA ta wiadomość jest na actionbar"
  title:
    title: "&2Przykładowy title"
    subtitle: "&aPrzykładowy subtitle"
    fadeIn: 10
    stay: 60
    fadeOut: 10
  sound: "AMBIENT_CAVE"
```
<hr>
Wyjaśnienia:
<br />chat - Wiadomość pokaże się na czacie
<br />actionbar - Wiadomość pokaże się na actionbar
<br />title - Wiadomość pokaże się na title i subtitle
<br />sound - Dźwięk jaki odtworzy się przy wysyłaniu wiadomości. Dźwięki znajdziesz tutaj: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html
