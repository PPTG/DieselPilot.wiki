============EN================
- In this project, I focus only on the blue controller.
- I performed all tests on V2 controllers (according to Chinese sales platforms).
- I refer to this version as “Wrench” due to the icon on the upper left button. Unfortunately, opening the controller does not reveal any markings, which does not facilitate compatibility checks.
- Theoretically, there are two versions of the controller:  with a sun icon (V1 “Sun”) and my (V2 “Wrench”) but the “sun” versions also differ in the display of the controller itself and the firmware of the remote control(different UI).
- In addition, there is the color of the plug, white or black, and as if that were not enough, there are also intermediate versions, such as the “sun” version and the new remote control UI.
- However, if you have all the necessary elements, just give it a try. Maybe you have a different version, but it might work—there are no rules :) 

==========PL=================
- W tym projekcie skupiam się tylko na niebieskim sterowniku,
- Wszystkie testy wykonywałem na sterownikach V2(według chińskich platform sprzedażowych)
- Roboczo nazywam tą wersję "Wrench" od ikonki na lewym górnym przycisku. Niestety rozkręcenie sterownika nie pokazuje żadnych oznaczeń co nie ułatwia sprawdzenia kompatybilności.
- Teoretycznie istnieją 2 wersje sterownika V1 "Sun" ze słoneczkiem oraz moja V2 "Wrench" natomiast wersje "Sun" różnią się jeszcze wyświetlaczem samego kontrolera oraz firmwarem samego pilota(Różny interface).
- Do tego dochodzi jeszcze kolor wtyczki biały albo czarny, a jakby tego było mało są także wersje pośrednie choćby wersja "słoneczkiem" i nowym UI pilota.
- Natomiast jeśli masz wszystkie potrzebne elementy po prostu spróbuj, być może masz inną wersję ale akurat zadziała nie ma reguły :) 
  
### Basic distinction/Podstawowe rozróżnienie ###

<img height="400" alt="IMG_20260109_223436" src="https://github.com/user-attachments/assets/7e7978de-8e84-47d3-b46a-30b4f8c237a4" />

### Version V2 "Wrench" ###
- Driver: Illegible/polished
- Remote: Illegible/polished
- Connector 3 pin triangular BLACK
- RF communication speed: 6.6 kbps
- Support ✅
- Photos of my controllers on which it works/Zdjęcia moich kontrolerów, na których to działa
<details>
<summary><strong>📸Galerry <- Click Me</strong></summary>
<p align="center">
  <img  height="400" alt="IMG_20260109_223436" src="https://github.com/user-attachments/assets/1de23130-cdca-46f9-bbbf-cf36d2c90a35" />
  <img  height="400" alt="IMG_20260109_223436" src="https://github.com/user-attachments/assets/6ab1dce6-81a8-4804-b49a-9e1fc421e449" />
  <img  height="900" alt="IMG_20260109_223436" src="https://github.com/user-attachments/assets/35157faa-089b-45ea-a119-a5a6b5fcc8b7" />
  <img  height="400" alt="IMG_20260109_223436" src="https://github.com/user-attachments/assets/3ce1a0d0-034f-4481-86bc-d5314c74ba94" />
  <img  height="300" alt="IMG_20260109_223436" src="https://github.com/user-attachments/assets/50333d4c-17df-4266-8b8a-35f1514e6fda" />
<p>
</details>

### Version V1.5 "SUN" ###
- Driver: Illegible/polished
- Remote: Illegible/polished
- Connector 3 pin triangular BLACK
- RF communication speed: 6.6 kbps
- Support ✅
<details>
<summary><strong>📸Gallery <- Click Me</strong></summary>
<p align="center">
  <img  height="400" alt="IMG_20260109_223436" src="https://github.com/user-attachments/assets/91e5c186-853b-4886-84d4-95a70e512940" />
  <img  height="400" alt="IMG_20260109_223436" src="https://github.com/user-attachments/assets/0f283cd3-dd21-4b08-b39b-02805bf2054f" />
  <img  height="400" alt="IMG_20260109_223436" src="https://github.com/user-attachments/assets/1e73f31c-baa0-4a6c-9c1d-71299c4c5981" />
  <img  height="900" alt="IMG_20260109_223436" src="https://github.com/user-attachments/assets/35157faa-089b-45ea-a119-a5a6b5fcc8b7" />
<p>
</details>


### Version V1 "SUN" ###
- Driver: TM1723
- Remote: hk32f030mf4p6(Cortex M0)
- Connector 3 pin triangular WHITE
- RF communication speed: 2.4 kbps
- Support ❌
<details>
<summary><strong>📸Gallery <- Click Me</strong></summary>
<p align="center">
  <img  height="400" alt="IMG_20260109_223436" src="https://github.com/user-attachments/assets/25632903-cb24-4965-86d7-d7fb90b41e60" />
  <img  height="400" alt="IMG_20260109_223436" src="https://github.com/user-attachments/assets/465c0f28-3921-448c-9eca-ede81f39ad3a" />
  <img  height="900" alt="IMG_20260109_223436" src="https://github.com/user-attachments/assets/e2fbf790-00be-4663-9054-a966009aad24" />
  <img  height="400" alt="IMG_20260109_223436" src="https://github.com/user-attachments/assets/ee8683f2-e023-4941-9736-e9bf57b7732c" />
<p>
</details>
DESCRIPTION:

#EN
- A very limited microcontroller, it sends only one value per frame. I managed to read it, but even if I add support, using this version means no LCD functionality and no original remote control, because DieselPilot would have to jump between menus to retrieve values one by one. In newer versions, everything works: the original DieselPilot remote control and the LCD controller, because it is more powerful and sends everything in the background via RF.

#PL
- Bardzo limitowany mikrokontroler, wysyła tylko jedną wartość co ramkę, udało mi się go rozczytać natomiast nawet jak dodam wsparcie użycie tej wersji oznacza brak funkcjonalności lcd oraz oryginalnego pilota ze względu na to ,że DieselPilot musiałby przeskakiwać między menu, aby pobierać wartości pojedynczo. W nowszych wersjach działa wszystko DieselPilot oryginalny Pilot oraz LCD kontrolera bo jest mocniejszy i wszystko wysyła w tle przez RF







