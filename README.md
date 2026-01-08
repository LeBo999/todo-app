aufgaben = []  


def aufgabe_hinzufuegen(aufgaben_liste, titel):
             """Fügt eine neue Aufgabe zur Liste hinzu."""
             neue_aufgabe = {
                 "titel": titel,
                 "erledigt": False
             }
             aufgaben_liste.append(neue_aufgabe)
             print(f"Aufgabe '{titel}' wurde hinzugefügt.")


def aufgaben_anzeigen(aufgaben_liste):
             """Zeigt alle Aufgaben an."""
             if not aufgaben_liste:
                 print("\nKeine Aufgaben vorhanden.")
                 return

             print("\nAktuelle Aufgaben:")
             for index, aufgabe in enumerate(aufgaben_liste, start=1):
                 status = "[x]" if aufgabe["erledigt"] else "[ ]"
                 print(f"{index}. {status} {aufgabe['titel']}")


def aufgabe_als_erledigt_markieren(aufgaben_liste):
             """Markiert eine Aufgabe als erledigt."""
             if not aufgaben_liste:
                 print("\nKeine Aufgaben zum Markieren vorhanden.")
                 return

             aufgaben_anzeigen(aufgaben_liste)

             try:
                 nummer = int(input("\nWelche Aufgabe ist erledigt? (Nummer eingeben): "))
             except ValueError:
                 print("Bitte eine gültige Zahl eingeben.")
                 return

             index = nummer - 1  

             if 0 <= index < len(aufgaben_liste):
                 aufgaben_liste[index]["erledigt"] = True
                 print(f"Aufgabe '{aufgaben_liste[index]['titel']}' wurde als erledigt markiert.")
             else:
                 print("Ungültige Nummer.")


def main():
             while True:
                 print("\nTo-Do-Liste")
                 print("1. Aufgabe hinzufügen")
                 print("2. Aufgaben anzeigen")
                 print("3. Aufgabe als erledigt markieren")
                 print("4. Beenden")

                 auswahl = input("Wählen Sie eine Option (1-4): ")

                 if auswahl == "1":
                     titel = input("Geben Sie die Aufgabe ein: ")
                     aufgabe_hinzufuegen(aufgaben, titel)

                 elif auswahl == "2":
                     aufgaben_anzeigen(aufgaben)

                 elif auswahl == "3":
                     aufgabe_als_erledigt_markieren(aufgaben)

                 elif auswahl == "4":
                     print("Programm beendet.")
                     break

                 else:
                     print("Ungültige Eingabe. Bitte wählen Sie eine Option von 1 bis 4.")

if __name__ == "__main__":
             main()
