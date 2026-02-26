# Soccer-Team-Guessing-Game
import random  

 

  

 

teams =[{"name":"Real Madrid", "Has your team won champions league in last 10 years":True, "Is your team based in spain": True, "Is your team based in england":False,"Is your team based in italy":False,"Is your team based in france":False,"Is your team based in germany":False,"Is your team from madrid":True,"Is your team from manchester":False,"Is your team from london":False,"Does your team wear red as primary color":False,"Does your team have blue in their home jersey": False,"Is your team's home stadium in the capital city of their country":True,"Does your team's name start with a B":False,"Is your team named after its city":True,"Is your team's logo circular":False},  

 

{"name":"Atletico Madrid", "Has your team won champions league in last 10 years":False, "Is your team based in spain": True, "Is your team based in england":False,"Is your team based in italy":False,"Is your team based in france":False,"Is your team based in germany":False,"Is your team from madrid":True,"Is your team from manchester":False,"Is your team from london":False,"Does your team wear red as primary color":False,"Does your team have blue in their home jersey": True,"Is your team's home stadium in the capital city of their country":True,"Does your team's name start with a B":False,"Is your team named after its city":True,"Is your team's logo circular":False},  

 

{"name":"Manchester United", "Has your team won champions league in last 10 years":False, "Is your team based in spain": False, "Is your team based in england":True,"Is your team based in italy":False,"Is your team based in france":False,"Is your team based in germany":False,"Is your team from madrid":True,"Is your team from manchester":True,"Is your team from london":False,"Does your team wear red as primary color":True,"Does your team have blue in their home jersey":False,"Is your team's home stadium in the capital city of their country":False,"Does your team's name start with a B":False,"Is your team named after its city":True,"Is your team's logo circular":False},  

 

{"name":"Manchester City", "Has your team won champions league in last 10 years":True, "Is your team based in spain": False, "Is your team based in england":True,"Is your team based in italy":False,"Is your team based in france":False,"Is your team based in germany":False,"Is your team from madrid":False,"Is your team from manchester":True,"Is your team from london":False,"Does your team wear red as primary color":False,"Does your team have blue in their home jersey": True,"Is your team's home stadium in the capital city of their country":False,"Does your team's name start with a B":False,"Is your team named after its city":True,"Is your team's logo circular":True},  

 

{"name":"Liverpool", "Has your team won champions league in last 10 years":True, "Is your team based in spain": False, "Is your team based in england":True,"Is your team based in italy":False,"Is your team based in france":False,"Is your team based in germany":False,"Is your team from madrid":False,"Is your team from manchester":False,"Is your team from london":False,"Does your team wear red as primary color":True,"Does your team have blue in their home jersey": False,"Is your team's home stadium in the capital city of their country":False,"Does your team's name start with a B":False,"Is your team named after its city":True,"Is your team's logo circular":False},  

 

{"name":"Chelsea", "Has your team won champions league in last 10 years":True, "Is your team based in spain": False, "Is your team based in england":True,"Is your team based in italy":False,"Is your team based in france":False,"Is your team based in germany":False,"Is your team from madrid":False,"Is your team from manchester":False,"Is your team from london":True,"Does your team wear red as primary color":False,"Does your team have blue in their home jersey": True,"Is your team's home stadium in the capital city of their country":True,"Does your team's name start with a B":False,"Is your team named after its city":True,"Is your team's logo circular":True},  

 

{"name":"Tottenham", "Has your team won champions league in last 10 years":False, "Is your team based in spain": False, "Is your team based in england":True,"Is your team based in italy":False,"Is your team based in france":False,"Is your team based in germany":False,"Is your team from madrid":False,"Is your team from manchester":False,"Is your team from london":True,"Does your team wear red as primary color":False,"Does your team have blue in their home jersey": False,"Is your team's home stadium in the capital city of their country":True,"Does your team's name start with a B":False,"Is your team named after its city":True,"Is your team's logo circular":False},  

 

{"name":"Arsenal", "Has your team won champions league in last 10 years":False, "Is your team based in spain": False, "Is your team based in england":True,"Is your team based in italy":False,"Is your team based in france":False,"Is your team based in germany":False,"Is your team from madrid":False,"Is your team from manchester":False,"Is your team from london":True,"Does your team wear red as primary color":True,"Does your team have blue in their home jersey": False,"Is your team's home stadium in the capital city of their country":True,"Does your team's name start with a B":False,"Is your team named after its city":False,"Is your team's logo circular":False},  

 

{"name":"PSG", "Has your team won champions league in last 10 years":False, "Is your team based in spain": False, "Is your team based in england":False,"Is your team based in italy":False,"Is your team based in france":True,"Is your team based in germany":False,"Is your team from madrid":False,"Is your team from manchester":False,"Is your team from london":False,"Does your team wear red as primary color":False,"Does your team have blue in their home jersey":True,"Is your team's home stadium in the capital city of their country":True,"Does your team's name start with a B":False,"Is your team named after its city":True,"Is your team's logo circular":True},  

 

{"name":"Bayern Munich", "Has your team won champions league in last 10 years":True, "Is your team based in spain": False, "Is your team based in england":False,"Is your team based in italy":False,"Is your team based in france":False,"Is your team based in germany":True,"Is your team from madrid":False,"Is your team from manchester":False,"Is your team from london":False,"Does your team wear red as primary color":True,"Does your team have blue in their home jersey": False,"Is your team's home stadium in the capital city of their country":False,"Does your team's name start with a B":True,"Is your team named after its city":True,"Is your team's logo circular":True},  

 

{"name":"Dortmud", "Has your team won champions league in last 10 years":False, "Is your team based in spain": False, "Is your team based in england":False,"Is your team based in italy":False,"Is your team based in france":False,"Is your team based in germany":True,"Is your team from madrid":False,"Is your team from manchester":False,"Is your team from london":False,"Does your team wear red as primary color":False,"Does your team have blue in their home jersey": False,"Is your team's home stadium in the capital city of their country":False,"Does your team's name start with a B":False,"Is your team named after its city":True,"Is your team's logo circular":True},  

 

{"name":"AC Milan", "Has your team won champions league in last 10 years":False, "Is your team based in spain": False, "Is your team based in england":False,"Is your team based in italy":True,"Is your team based in france":False,"Is your team based in germany":False,"Is your team from madrid":False,"Is your team from manchester":False,"Is your team from london":False,"Does your team wear red as primary color":True,"Does your team have blue in their home jersey": False,"Is your team's home stadium in the capital city of their country":False,"Does your team's name start with a B":False,"Is your team named after its city":True,"Is your team's logo circular":False},  

 

{"name":"Inter Milan", "Has your team won champions league in last 10 years":False, "Is your team based in spain": False, "Is your team based in england":False,"Is your team based in italy":True,"Is your team based in france":False,"Is your team based in germany":False,"Is your team from madrid":False,"Is your team from manchester":False,"Is your team from london":False,"Does your team wear red as primary color":False,"Does your team have blue in their home jersey": True,"Is your team's home stadium in the capital city of their country":False,"Does your team's name start with a B":False,"Is your team named after its city":True,"Is your team's logo circular":False},  

 

{"name":"Juventus", "Has your team won champions league in last 10 years":False, "Is your team based in spain": False, "Is your team based in england":False,"Is your team based in italy":True,"Is your team based in france":False,"Is your team based in germany":False,"Is your team from madrid":False,"Is your team from manchester":False,"Is your team from london":False,"Does your team wear red as primary color":False,"Does your team have blue in their home jersey": False,"Is your team's home stadium in the capital city of their country":False,"Does your team's name start with a B":False,"Is your team named after its city":False,"Is your team's logo circular":False},  

 

{"name":"Barcelona", "Has your team won champions league in last 10 years":True, "Is your team based in spain": True, "Is your team based in england":False,"Is your team based in italy":False,"Is your team based in france":False,"Is your team based in germany":False,"Is your team from madrid":False,"Is your team from manchester":False,"Is your team from london":False,"Does your team wear red as primary color":True,"Does your team have blue in their home jersey": True,"Is your team's home stadium in the capital city of their country":False,"Does your team's name start with a B":True,"Is your team named after its city":True,"Is your team's logo circular":False}  

 

]  

 

  

 

  

 

def turn(teams):  

 

  

 

    posteams = teams.copy()  

 

    print("Think of a Soccer team from the top 6 leagues.\nPlease answer in 'True' or 'False' for the following questions:")  

 

  

 

    counselect = False  

 

    cityselect = False  

 

  

 

    for key in teams[0].keys():  

 

        if key == "name":    

 

            continue    

 

 

 

        if counselect and key.startswith("Is your team based in"):  

 

            continue  

 

        if cityselect and key.startswith("Is your team from"):  

 

            continue   

 

  

 

        useinput = input(f"{key}: ").strip().lower()  

 

  

 

        while useinput not in["true", "false"]:  

 

            useinput = input("Invalid input! Please enter 'true' or 'false': ").strip().lower()  

 

        useanswer = useinput == "true"  

 

        if key.startswith("Is your team based in") and useanswer:  

 

            counselect = True  

 

        if key.startswith("Is your team from") and useanswer:  

 

            counseelct = True  

 

 

 

        posteams = [team for team in posteams if team[key] == useanswer]  

 

 

 

        if len(posteams) == 1:  

 

            guessteam = input("Are you thinking about " + posteams[0]["name"] + ("(yes/no)")).strip().lower()  

 

            quotes = ["Yoohoo, I guessed it right!", "Yay, I told you I could guess the the team you were thinking of", "Hooray, I am a genius!"]  

 

            if guessteam == "yes":  

 

                randquote = random.choice(quotes)  

 

                print(randquote)  

 

                return  

 

            elif guessteam == "no":  

 

                actteam = input("What team are you thinking of: ")  

 

                print("Oh, I totally forgot about that.\nPlease try again with a different team.")  

 

                return  

 

        elif len(posteams) == 0:  

 

            print("No teams match your answers. Try again with different responses!")  

 

            return  

 

  

 

    print("Final possible teams:", [team["name"] for team in posteams])  

 

turn(teams)  

 

 

 
