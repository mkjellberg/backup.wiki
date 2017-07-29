"""Testspel
"""
import time
import random
import os
import sys
import os.path
import json
import gc

class Dominus(object):
	"""docstring for Warrior"""
	def __init__(self, name, reputation, gold, location, residence, shout, special):
		#super(Warrior, self).__init__()
		self.name = name
		self.reputation = reputation
		self.location = location
		self.residence = residence
		self.gold = gold
		self.shout = shout
		self.special = special
	def shout(self):
		print ("fuck yallllll")

class Location(object):
	def __init__(self, name, listName, reqReputation):
		self.name = name
		self.listName = listName
		self.reqReputation = reqReputation


class Residence(object):
	def __init__(self, name, listName, numGladiators):
		self.name = name
		self.listName = listName
		self.numGladiators = numGladiators


class Gladiator(object):
	"""docstring for Warrior"""
	def __init__(self, name, level, weapon, armor, health, exp, shout, special):
		self.name = name
		self.level = level
		self.weapon = weapon
		self.armor = armor
		self.health = 100
		self.exp = exp
		self.shout = shout
		self.special = special
		self.kills = 0
		self.listName = str(self.name) + ' - Level: ' + str(self.level) + ' - Weapon: ' + str(self.weapon.name) + self.weapon.statText + ' - Armor: ' + str(self.armor.name) + self.armor.statText 
	def shout(self):
		print ("fuck yallllll")
	def actualDamage(self, taker):
		hit = random.randint(self.weapon.minDamage, self.weapon.maxDamage)
		hit -= taker.armor.armorValue
		if hit < 0:
			hit = 0
		return hit

class Slave(object):
	"""docstring for Warrior"""
	def __init__(self, name, listName, level, price):
		self.name = name
		self.listName = listName
		self.level = level
		self.price = price


class Enemy(object):
	"""docstring for Goblin"""
	def __init__(self, name, level, weapon, armor):
		self.name = name
		self.level = level
		self.weapon = weapon
		self.armor = armor
		self.health = 100
		self.kills = 0
		self.listName = str(self.name) + ' - level: ' + str(self.level)

	def actualDamage(self, taker):
		hit = random.randint(self.weapon.minDamage, self.weapon.maxDamage)
		hit -= taker.armor.armorValue
		if hit < 0:
			hit = 0
		return hit

class Tournament(object):
	"""docstring for ClassName"""
	def __init__(self, name, listName, numFighters, numAudience, minLvl, maxLvl, minReputation):
		self.name = name
		self.listName = listName
		self.numFighters = numFighters
		self.numAudience = numAudience
		self.minLvl = minLvl
		self.maxLvl = maxLvl
		self.minReputation = minReputation

class WeaponItem(object):
	def __init__(self,  name, minDamage, maxDamage, price):
		self.type = 'weapon'
		self.name = name
		self.minDamage = minDamage
		self.maxDamage = maxDamage
		self.price = price
		self.statText = '(Damage: ' + str(self.minDamage) + '-' + str(self.maxDamage) + ')'
		self.listName = self.name.ljust(shopNameLjust) + '-' + str(self.price).rjust(shopCostRjust) + ' gold ' + self.statText
		self.armoryName = self.name.ljust(shopNameLjust) + '- (Damage:' + str(self.minDamage) + '-' + str(self.maxDamage) + ')'

class ArmorItem(object):
	def __init__(self, name, armorValue, price):
		self.type = 'armor'
		self.name = name
		self.armorValue = armorValue
		self.price = price
		self.statText = '(Armor:' + str(self.armorValue) + ')'
		self.armoryName = self.name.ljust(shopNameLjust) + '- ' + self.statText
		self.listName = self.name.ljust(shopNameLjust) + '-' + str(self.price).rjust(shopCostRjust) + ' gold ' + self.statText 

class Nothing(object):
	def __init__(self, name, listName):
		self.name = name
		self.listName = listName
		self.armoryName = 'None'





"""
STARTUP FUNCTIONS
"""

def start():
	print ('------------------------')
	print ('   - Gladiator 0.2 -')
	print ('------------------------')
	
	global saveFile
	global saveDir
	#print ('This gamefile is located in: ' + sys.path[0])
	fileFolder = sys.path[0]
	saveDir = sys.path[0] + '\\' + 'saveFiles'
	#print ('The savefile will be saved in: ' + saveDir)
	if not os.path.exists(saveDir):
	    os.makedirs(saveDir)

	startOptionsList = ['New Game', 'Load Game']

	for index, action in enumerate(startOptionsList, start = 1):
		print (str(index) + ': ' + action)

	chosenAction = input('\nChoose: ')

	for index, action in enumerate(startOptionsList, start = 1):
		if str(index) == chosenAction:
			chosenAction = action

	if chosenAction == 'New Game':
		#newOrLoad = 'done'
		newGame()
	elif chosenAction == 'Load Game':
		#newOrLoad = 'done'
		chooseLoadFile()
	else:
		print ('... lets try this again\n')
		start()

def newGame():
	refreshDominus()
	typedName = input('What is your name? ')
	if len(typedName) >= 1:
	 	dominus.name = typedName
	else:
		print ('... lets try this again\n')
		start()
	#gladiator.name = "Retard"
	#gladiator.shout = input('What is your motto? ')
	dominus.shout = "Whats going on?"

	print ('\nWelcome Dominus ' + dominus.name + "\n")
	readyForSaves()

def refreshDominus():
	global dominus
	#Setup for dominus: (name, reputation, gold, location, house, shout, special)
	dominus = Dominus('tempName', 0, 300, outlands , tent, 'Cmon you sacks of shit', '')

def chooseLoadFile():
	#print('We will look for files in: ' + saveDir)
	print('\nSaved Dominus for you to play: ')
	print ('------------------------')
	if  os.listdir(saveDir) == []:
		print('There are no saved dominus\n\n')
		start()
	fileList = []
	for file in os.listdir(saveDir):
		if file.endswith('.txt'):
			fileName = str(file)
			#print(fileName)
			#print(fileName.split('_')[0])
			fileList.append(fileName.split('_')[0])
		else:
			print('There are no saved dominus\n\n')

	for index, action in enumerate(fileList, start = 1):
		print (str(index) + ': ' + action)

	chosenAction = input('\nChoose: ')

	if str(chosenAction) in [str(x) for x,y in enumerate(fileList, start = 1)]:
		for index, action in enumerate(fileList, start = 1):
			if str(index) == chosenAction:
				saveFileName = action + '_saveGame.txt'
				loadGame(saveFileName)
	else:
		print ('... lets try this again\n')
		start()

def loadGame(saveFileName):
	saveFile = saveDir + '\\' + saveFileName
	print (saveFile)

	with open(saveFile, 'r') as f:
		h = json.load(f)
	f.close()

	global gladiator
	gladiator = Gladiator(h['name'], h['weaponName'], h['minDamage'], h['maxDamage'], h['health'], h['maxHP'], h['armorName'], h['armorValue'], h['headgearName'], h['headgearArmor'], h['exp'], h['gold'], h['shout'], h['special'])

	print('\nLoaded file for dominus: ' + dominus.name + '\n')


def readyForSaves():
	global saveFile
	saveFile = saveDir + '\\' + dominus.name + '_saveGame.txt'


def saveGame():
	print (saveFile)
	if not os.path.exists(saveFile):
		print ('does not exist, lets try and create it')
		open(saveFile, 'a').close()

	print('\nSaving file for dominus: ' + dominus.name + '\n')

	dominusDict = vars(dominus)

	with open(saveFile, 'w') as f:
		json.dump(dominusDict, f)
	f.close()
	
def restartOrNot():
	answer = input('Do you wish to play again? (y/n): ')
	if answer == 'y' or answer == 'n':
		if answer == 'y':
			GAME()
			return answer
		elif answer == 'n':
			print('Welcome to play again\n')
			return answer
	else:
		print ('... lets try this again\n')
		restartOrNot()












"""
STATUS FUNCTIONS - (name, reputation, gold, location, residence, shout, special):
"""
def showStats():
	reputationName = refreshReputation()
	print ('\nYou now have the current stats:')
	print ('------------------------')
	print ('Name: ' + dominus.name)
	print ('Reputation: ' + str(dominus.reputation) + ' - ' + str(reputationName))
	print ('Gold: ' + str(dominus.gold))
	print ('Location: ' + str(dominus.location.listName))
	print ('Residence: ' + str(dominus.residence.listName))
	print ('\nYou own these gladiators:')
	print ('------------------------')
	for listObject in gc.get_objects():
	    if isinstance(listObject, Gladiator):
	        print (str(listObject.name) + ' - level: ' + str(listObject.level) + ' - Weapon: ' + listObject.weapon.name + '(' + str(listObject.weapon.minDamage) + '-' + str(listObject.weapon.maxDamage) +')' + ' - Armor: ' + listObject.armor.name + '(' + str(listObject.armor.armorValue) + ')')
	print ('------------------------\n')
	print ('Armory:')
	print ('------------------------')
	listForPrint = []
	for item in armoryList:
		if item not in listForPrint and item.name != 'Nothing':
			listForPrint.append(item)
	for item in listForPrint:
		print ('x' + str(armoryList.count(item)) + ' ' + item.name.ljust(statsArmoryLjust) + ' - ' + item.statText )
	print ('------------------------\n')


def refreshReputation():
	if dominus.reputation < 10:
		return 'nobody'
	else:
		return 'better add some new names'













"""
INDEX FUNCTIONS
"""
def refreshGladiatorList():
	howMantGladiators = []
	for listObject in gc.get_objects():
	    if isinstance(listObject, Gladiator):
	        howMantGladiators.append(listObject)
	return len(howMantGladiators)


def refreshSlaves():
	#Setup for slaves: (name, listName, level, price)
	weakSlave = Slave('Weak slave', 'Weak Slave - lvl: 1 - cost: 100g', 1, 100)
	averageSlave = Slave('Average slave', 'Average Slave - lvl: 3 - cost: 1000g', 3, 1000)


	global slaveList
	slaveList = []
	for listObject in gc.get_objects():
	    if isinstance(listObject, Slave):
	        slaveList.append(listObject)
	slaveList.append(noneNothing)

def refreshFighterList():
	global fighterList
	fighterList = []
	for listObject in gc.get_objects():
	    if isinstance(listObject, Gladiator):
	        fighterList.append(listObject)
	fighterList.append(noneNothing)

def refreshEnemies(numEnemies):
	enemyNameList = ['Malformed', 'Larva', 'Halfwit', 'Deformation', 'Pollution', 'Sick Frog', 'Hollow Boor', 'Cricket', 'Inferior Vermin']
	enemiesDict = {}
	for x in range(numEnemies):
		randomName = random.choice(enemyNameList)
		enemyNameList.remove(randomName)
		enemiesDict[str(randomName)] = 10

	#Setup for enemies: (name, level, weapon, armor)
	for x in enemiesDict.keys():
		enemiesDict[str(x)] = Enemy(str(x), random.randint(1,5), noWeapon, noArmor)

	global enemyList
	enemyList = []
	for listObject in gc.get_objects():
	    if isinstance(listObject, Enemy):
	        enemyList.append(listObject)

def refreshStartingWeapons():
	global noWeapon
	noWeapon = WeaponItem('Bare Hands', 1, 3, 0)
	global noArmor
	noArmor = ArmorItem('No Armor', 0, 0)


def refreshShop():
	#Setup for weapon items: (name, armoryName, minDamage, maxDamage, price)
	brassKnuckles = WeaponItem('Brass Knuckles', 3, 3, 100)
	rustyDagger = WeaponItem('Rusty Dagger', 3, 5, 200)
	shinySword = WeaponItem('Shiny Sword', 8, 12, 1000)

	#Setup for armor items: (listName, name, armoryName armorValue, price)
	silverTapedPlate = ArmorItem('Silvertaped Cardboard', 1, 100)
	#mechaSuit = ArmorItem('Mecha Suit              - 50.000 gold (Armor: 100)', 'Mecha Suit', 100, 50000)

	#Setup for headgear items: 
	#strangeGlowMask = headgearItem('Strange Glowing Mask    -      0 gold (Unknown)', 'Strange Glowing Mask', 0, 'strangeGlowingMask', 0)
	
	global shopList
	shopList = []
	itemTypes = [WeaponItem, ArmorItem]
	for types in itemTypes:
		for listObject in gc.get_objects():
		    if isinstance(listObject, types):
		    	if listObject.name == 'Bare Hands' or listObject.name == 'No Armor':
		    		pass
	    		else:
		        	shopList.append(listObject)
	shopList.append(shopNothing)



def refreshTournaments():
	#Setup for tournaments: (name, listName, numFighters, numAudience, minLvl, maxLvl, minReputation)
	slumFest = Tournament('Slum Fest', 'Slum Fest - Fighters: 4 - Audience 90 - lvl: 1-5', 4, 90, 1, 5, 0)
	
	global tournamentList
	tournamentList = []
	for listObject in gc.get_objects():
	    if isinstance(listObject, Tournament):
	        tournamentList.append(listObject)
	tournamentList.append(noneNothing)

def refreshLocations():
	#Setup for locations: (name, listName, reqReputation)
	global outlands
	outlands = Location('Outlands', 'Outlands - a place for fresh beginnings', 0)

def refreshResidences():
	#Setup for houses: (name, listName, numGladiators)
	global tent
	tent = Residence('Tent', 'Tent - place for 1 gladiator(outside)', 1)
	camp = Residence('Camp', 'Camp - place for 2 gladiators', 2)

	global residenceList
	residenceList = []
	for listObject in gc.get_objects():
	    if isinstance(listObject, Residence):
	        residenceList.append(listObject)
















"""
SHOP FUNCTIONS
"""
def buyItem(item):
	print ('\nYou have chosen to buy item: ' + item.name)
	if dominus.gold >= item.price:
		answer = input('Are you sure (y/n): ')
		if answer == 'y' or answer == 'n' or answer == '':
			if answer == 'y':
				pass
			elif answer == 'n':
				GAME()
		else:
			print ('... lets try this again\n')
			buyItem(item)
		print ('\nBought item: ' + item.name)

		dominus.gold -= item.price
		armoryList.remove(noneNothing)
		armoryList.append(item)
		armoryList.append(noneNothing)

	else:
		print('You are too poor, Poor McPoorFace! Go fight some battles!\n\n')














"""
SLAVE MARKET FUNCTIONS
"""
def buySlave(slave):
	print ('\nYou have chosen to buy slave: ' + slave.name)
	if dominus.gold >= slave.price:
		answer = input('Are you sure (y/n): ')
		if answer == 'y' or answer == 'n' or answer == '':
			if answer == 'y':
				pass
			elif answer == 'n':
				GAME('y')
		else:
			print ('... lets try this again\n')
			buyItem(slave)
		print ('\nBought slave: ' + slave.name)

		dominus.gold -= slave.price

		#Setup for gladiator: (name, level, weapon, armor, health, maxHP, exp, shout, special)
		newGladiatorName = gladiatorName()
		gladiators[str(newGladiatorName)] = Gladiator(str(newGladiatorName), slave.level, noWeapon, noArmor, 100, 0, 'tempShout', '')

		showStats()

	else:
		print('You are too poor, Poor McPoorFace! Go fight some battles!\n\n')



def gladiatorName():
	newGladiatorName = input('\nWhat will his name be? ')
	if str(newGladiatorName) not in gladiators and len(newGladiatorName)>=1:
		gladiators[str(newGladiatorName)] = 10
		return newGladiatorName
	else:
		print ('You already have a gladiator by the name of: ' + newGladiatorName)
		print ('... lets try this again\n')
		newGladiatorName = gladiatorName()
		return newGladiatorName
















"""
TOURNAMENT FUNCTIONS
"""
def fight(place, fighter):
	print ('\nTournament ' + place.name + ' begins!!!\n')
	refreshEnemies(place.numFighters - 1)
	stillAliveList = []
	resultList = []
	stillAliveList.append(fighter)
	for x in enemyList:
		stillAliveList.append(x)

	print ('These are the combatants:')
	print ('------------------------')
	for x in stillAliveList:
		x.kills = 0
		x.health = 100
		resultList.append(x)
		print (str(x.name).ljust(18) + ' - Level: ' + str(x.level) + ' - Dmg: ' + str(x.weapon.minDamage) + '-' + str(x.weapon.maxDamage) + ' - Armor: ' + str(x.armor.armorValue))
	print ('------------------------')
	time.sleep(3)

	while len(stillAliveList) >= 2:
		#print ('These are still alive: ' + str([x.name for x in stillAliveList]))
		roundList = []
		for x in stillAliveList:
			roundList.append(x)
		giver = random.choice(roundList)
		#print ('giver: ' + giver.name)
		roundList.remove(giver)
		taker = random.choice(roundList)
		#print ('taker: ' + taker.name)

		hit = giver.actualDamage(taker)
		taker.health -= hit
		time.sleep(.3)
		print (giver.name + ' hits ' + taker.name + ' for ' + str(hit) + '.\n' + taker.name + ' has '  + str(taker.health) + " health points left\n")

		for x in stillAliveList:
			if x.health <= 90:
				print ('\n\n' + giver.name + ' has killed ' + x.name + '!')
				giver.kills += 1
				stillAliveList.remove(x)
				if len(stillAliveList) >= 2:
					print ('------------------------')
					print ('Fighters still alive: ')
					for x in stillAliveList:
						print (x.name.ljust(fightersStillAliveHpLjust) + ' - hp: ' + str(x.health))
					print ('------------------------')
					time.sleep(2)


	
	print ('\n\nThe battle is over! Results: ')
	print ('------------------------')
	print (' - Winner: ' + stillAliveList[0].name + ' -\n')
	dominusEarnings = int(fighter.kills*place.numAudience/(len(resultList)-1))
	print (fighter.name + ' killed ' + str(fighter.kills) + ' - Earned: ' + str(dominusEarnings) + ' gold for your house\n' )
	dominus.gold += dominusEarnings

	shitList = []
	for x in enemyList:
		if x.kills >= 1:
			earnings = int(x.kills*place.numAudience/(len(resultList)-1))
			print (x.name.ljust(tournamentResultNameLjust) + '- killed ' + str(x.kills) + ' - Earned: ' + str(earnings).rjust(tournamentResultEarnedRjust) + ' gold')
		else:
			shitList.append(x)
	if shitList:
		print ('The rest are not worthy of mention')
	print ('------------------------\n\n')
	time.sleep(3)













"""
OTHER FUNCTIONS(SORT LATER)
"""

def equipItem(fighter, item):
	if item.type == 'weapon':
		if fighter.weapon.name == 'Bare Hands':
			pass
		else:
			armoryList.append(fighter.weapon)
		fighter.weapon = item
	elif item.type == 'armor':
		if fighter.armor.name == 'No Armor':
			pass
		else:
			armoryList.append(fighter.armor)
		fighter.armor = item
	print ('Equipped ' + fighter.name + ' with ' + item.name)
	armoryList.remove(item)



"""
MAKE A CHOICE FROM A LIST FUNCTION
"""
def choiceFromAList(title, listToChooseFrom, whatToShow, exitText):
	#attributeToShow = whatToShow
	print ('\n' + title)
	print ('------------------------')
	for index, listItem in enumerate(listToChooseFrom, start = 1):
		print (str(index) + ': ' + getattr(listItem, whatToShow))
	print ('------------------------')

	chosenItem = input('\nChoose: ')

	for index, listItem in enumerate(listToChooseFrom, start = 1):
		if listItem.name == 'Nothing':
			nothingIndex = index

	if str(chosenItem) in str([x for x,y in enumerate(listToChooseFrom, start = 1)]):
		for index, listItem in enumerate(listToChooseFrom, start = 1):
			if str(index) == chosenItem and str(index) != str(nothingIndex):
				return listItem
			elif str(index) == str(nothingIndex):
				print (exitText +'\n')

	else:
		print ('... lets try this again\n')
		GAME('y')


"""
LIST STUFF
"""
def refreshChoiceTexts():
	global noneNothing
	noneNothing = Nothing('Nothing', 'None')
	global normalExitText
	normalExitText = 'You selected to exit'

	global shopTitle
	shopTitle = 'Shop - ' + str(dominus.location.name) + '\nWhat will it be? - You have: ' + str(dominus.gold) + ' gold'
	global shopExitText
	shopExitText = 'You selected to exit the shop'
	global shopNothing
	shopNothing = Nothing('Nothing', 'Nothing'.ljust(shopNameLjust) + '- Exit shop')

	global slaveMarketTitle
	slaveMarketTitle = 'Slave market - ' + str(dominus.location.name) + '\nAnyone you like? - You have: ' + str(dominus.gold) + ' gold'

	global tournamentTitle
	tournamentTitle = 'Tournaments in ' + dominus.location.name + '\nWhere will you fight?'

	global gladiatorToFightTitle
	gladiatorToFightTitle = 'Gladiators - Who will fight for you?'

	global gladiatorToEquipTitle
	gladiatorToEquipTitle = 'Gladiators - Who do you wish to change equipment on?'

	global equipGladiatorTitle
	equipGladiatorTitle = 'Armory - What do you wish to equip?'




"""
EVERY ROUND FUNCTIONS
"""
def whatToDo():
	print ('\nWhat will house ' + dominus.name + ' do this day?')

	whatToDoList = ['Battle in a tournament', 'Shop', 'Equip gladiator', 'Visit the slavers market', 'Show current stats', 'Quit']

	for index, action in enumerate(whatToDoList, start = 1):
		print (str(index) + ': ' + action)

	chosenAction = input('\nChoose: ')

	for index, action in enumerate(whatToDoList, start = 1):
		if str(index) == chosenAction:
			return action


#Setup for choiceFromAList: (title, listToChooseFrom, nothingListName, exitText)

def GAME(continueToPlay):
	while continueToPlay == 'y':
		action = whatToDo()
		if action == 'Battle in a tournament':
			place = choiceFromAList(tournamentTitle, tournamentList, 'listName', normalExitText)
			if place:
				refreshFighterList()
				fighter = choiceFromAList(gladiatorToFightTitle, fighterList, 'listName', normalExitText )
				if fighter:
					fight(place, fighter)
		elif action == 'Shop':
			item = choiceFromAList(shopTitle, shopList, 'listName', shopExitText)
			if item:
				buyItem(item)
		elif action == 'Equip gladiator':
			refreshFighterList()
			fighter = choiceFromAList(gladiatorToEquipTitle, fighterList, 'listName', normalExitText)
			if fighter:
				item = choiceFromAList(equipGladiatorTitle, armoryList, 'armoryName', normalExitText)
				if item:
					equipItem(fighter, item)
		elif action == 'Visit the slavers market':
			numGladiators = refreshGladiatorList()
			if dominus.residence.numGladiators > numGladiators:
				slave = choiceFromAList(slaveMarketTitle, slaveList, 'listName', normalExitText)
				if slave:
					buySlave(slave)
			else:
				print ('You dont have room for more slaves')
		elif action == 'Show current stats':
			showStats()
		elif action == 'Save':
			readyForSaves()
			saveGame()
		elif action == 'Quit':
			continueToPlay = 'n'

		else:
			print('... lets try this again\n')


def refreshTextAdjustMents():
	global shopNameLjust
	shopNameLjust = 25
	global shopCostRjust
	shopCostRjust = 8
	global statsArmoryLjust
	statsArmoryLjust = 27
	global tournamentResultNameLjust
	tournamentResultNameLjust = 20
	global fightersStillAliveHpLjust
	fightersStillAliveHpLjust = 18
	global tournamentResultEarnedRjust
	tournamentResultEarnedRjust = 4

"""
STARTUP
"""

global enemy
global gladiators
global armoryList
armoryList = []
gladiators = {}
#clear = os.system('cls')
refreshTextAdjustMents()
refreshStartingWeapons()
refreshLocations()
refreshResidences()


refreshDominus()
dominus.name = 'Marcus'
#start()
refreshChoiceTexts()
refreshShop()
Claus = Gladiator('Claus', 3, noWeapon, noArmor, 100, 0, 'tempShout', '')
refreshTournaments()
refreshFighterList()
refreshSlaves()
armoryList.append(noneNothing)
"""
GAME
"""
#global continueToPlay
continueToPlay = 'y'
GAME(continueToPlay)



