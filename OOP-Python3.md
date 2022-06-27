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


