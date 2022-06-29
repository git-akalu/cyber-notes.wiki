![OOP](![](https://carbon.now.sh/?bg=rgba%28171%2C+184%2C+195%2C+1%29&t=seti&wt=none&l=python&width=680&ds=true&dsyoff=20px&dsblur=68px&wc=true&wa=true&pv=56px&ph=56px&ln=false&fl=1&fm=Hack&fs=14px&lh=133%25&si=false&es=2x&wm=false&code=class%2520Man%253A%2520%2520%2520%2520%2520%250A%2520%2520%2520%2520species%2520%253D%2520%2522Homo%2520sapiens%2522%2520%2520%2520%2523class%2520attribute%2520%2520%2520%2520%250A%2520%2520%2520%2520def%2520__init__%28self%252C%2520name_inst%253Astr%252C%2520age_inst%253Aint%29%253A%2520%2523inistance%2520attribute%2520%2520%2520%2520%250A%2520%2520%2520%2520%2520%2520%2520%2520self.name%2520%253D%2520name_inst%2520%2520%2520%2520%2520%2520%2520%2520%2520%250A%2520%2520%2520%2520%2520%2520%2520%2520self.age%2520%253D%2520age_inst%2520%2520%2520%2520%2520%2520%2520%2520%250A%2520%2520%2520%2520%2520%2520%2520%2520%250Ame%2520%253D%2520Man%28%2522Scooby%2522%252C%25205%29%2520%2523instanciating%2520the%2520class%250Abuddy%2520%253D%2520Man%28%2522Shaggy%2522%252C%252010%29%250A%250Aprint%28me.name%29%250Aprint%28me.age%29%250Aprint%28me.species%29%250A%250A%250AScooby%250A5%250AHomo%2520sapiens%250A))
class Man:     
species = "Homo sapiens"   #class attribute    
    def __init__(self, name_inst:str, age_inst:int): #inistance attribute    
        self.name = name_inst         
        self.age = age_inst        
        
me = Man("Scooby", 5) #instanciating the class
buddy = Man("Shaggy", 10)

print(me.name)
print(me.age)
print(me.species)


Scooby
5
Homo sapiens


