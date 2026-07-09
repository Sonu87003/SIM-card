# SIM-card
A real-life Sim Card and Bank Account management system created using Python OOPs concepts like Encapsulation and Data Validation.

class SimCard:
    def __init__(self, Mobile_number, talktime, data):
        self.Mobile_number = Mobile_number
        self.__talktime = talktime
        self.__data = data
    def check_status(self):
        print("\n---SIM CARD STATUS---")
        print(f"Mobile Number: {self.Mobile_number}")
        print(f"Talktime Balance: ₹{self.__talktime}")
        print(f"Data: {self.__data} GB")
        print("------------------------------------")
    def recharge(self, amount):
        if amount > 0:
            self.__talktime += amount
            print(f"✅ ₹{amount} Ka Recharge Safal Hua!")
        else:
            print(f"Galat ₹{amount} dala hai")
    
    def make_call(self, duration):
        if duration > 0 and self.__talktime >= duration:
            self.__talktime -= duration  
            print(f"📞 Call connected! Aapne {duration} minute baat ki.")
        elif duration > self.__talktime:
            print("❌ Inward call facility only! Balance khatam, recharge karwayen.")
        else:
            print("❌ Galat duration!")

Sim1 = SimCard("989098909",50, 1.5)
Sim1.check_status()
Sim1.recharge(100)
Sim1.check_status()
Sim1.make_call(20)
Sim1.check_status()
Sim1.make_call(500)
