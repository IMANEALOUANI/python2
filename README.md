# python2
Exercice 1 : Mini-calculatrice 

try:
    # a. Demande à l'utilisateur deux nombres
    nb1 = float(input("Entrez le premier nombre : "))
    nb2 = float(input("Entrez le deuxième nombre : "))

    # b. Propose un menu d'opérations
    print("\nOpérations disponibles : +, -, *, /")
    operateur = input("Choisissez l'opérateur : ")

    # c & e. Calcul et gestion d'erreurs (opérateur et division par zéro)
    resultat = None
    erreur = None

    if operateur == "+":
        resultat = nb1 + nb2
    elif operateur == "-":
        resultat = nb1 - nb2
    elif operateur == "*":
        resultat = nb1 * nb2
    elif operateur == "/":
        if nb2 == 0:
            erreur = "Division par zéro impossible."
        else:
            resultat = nb1 / nb2
    else:
        erreur = "Opérateur invalide."

    # d. Affiche le tout via une f-string
    if erreur:
        print(f"Erreur : {erreur}")
    else:
        print(f"Résultat : {nb1} {operateur} {nb2} = {resultat}")

except ValueError:
    print("Erreur : Veuillez entrer des nombres valides.")

    
    Exercice 2 : Conversion de températures 

print("\n--- Menu de Conversion ---")
print("1. Celsius vers Fahrenheit et Kelvin")
print("2. Fahrenheit vers Celsius (Conversion inverse)")
choix = input("Votre choix (1 ou 2) : ")

try:
    if choix == "1":
        # a. Lecture en Celsius
        c = float(input("Entrez la valeur en Celsius (°C) : "))
        # b. Calculs
        f = c * 9/5 + 32
        k = c + 273.15
        # c. Affichage récapitulatif
        print(f"{c}°C = {f}°F = {k}K")
    
    elif choix == "2":
        # d. Lecture en Fahrenheit
        f = float(input("Entrez la valeur en Fahrenheit (°F) : "))
        c = (f - 32) * 5/9
        print(f"{f}°F = {c:.2f}°C")
    else:
        print("Choix invalide.")

except ValueError:
    print("Erreur : Saisie numérique invalide.")


    Exercice 3 : Analyse de texte ---

# a. Demande une phrase
phrase = input("\nEntrez un mot ou une phrase : ")

# b. Calculs et affichages
print(f"Longueur : {len(phrase)} caractères")
print(f"Majuscules : {phrase.upper()}")
print(f"Minuscules : {phrase.lower()}")
print(f"Inversion : {phrase[::-1]}")

# c. Vérification de palindrome (Bonus)
# On retire les espaces et on met en minuscule pour une vérification fiable
phrase_epuree = phrase.lower().replace(" ", "")
est_palindrome = phrase_epuree == phrase_epuree[::-1]
print(f"Est un palindrome ? {'Oui' if est_palindrome else 'Non'}")

# d. Note sur l'immutabilité
# Modifier 'phrase' créerait en réalité un nouvel objet en mémoire.
# L'originale reste intacte si on ne réaffecte pas le résultat à la variable.
