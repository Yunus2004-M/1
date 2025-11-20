import random
from enum import Enum

class Rang(Enum):
    QALQON = "♠"
    YURA = "♥" 
    XAŞA = "♦"
    CHILLA = "♣"

class Karta:
    def __init__(self, rang, qiymat):
        self.rang = rang
        self.qiymat = qiymat
    
    def __str__(self):
        qiymat_nomi = {6: '6', 7: '7', 8: '8', 9: '9', 10: '10', 
                       11: 'J', 12: 'Q', 13: 'K', 14: 'A'}
        return f"{qiymat_nomi[self.qiymat]}{self.rang.value}"
    
    def __repr__(self):
        return self.__str__()

class KartaQutisi:
    def __init__(self):
        self.kartalar = []
        self.yarat_kartalar()
    
    def yarat_kartalar(self):
        for rang in Rang:
            for qiymat in range(6, 15):  # 6 dan A gacha
                self.kartalar.append(Karta(rang, qiymat))
    
    def aralashtir(self):
        random.shuffle(self.kartalar)
    
    def karta_ol(self):
        if self.kartalar:
            return self.kartalar.pop()
        return None

class Oyinchi:
    def __init__(self, nomi):
        self.nomi = nomi
        self.qo'l = []
        self.davraldi = False
    
    def karta_ol(self, karta):
        self.qo'l.append(karta)
    
    def karta_chiqar(self, karta_index):
        if 0 <= karta_index < len(self.qo'l):
            return self.qo'l.pop(karta_index)
        return None
    
    def qo_lni_sarala(self):
        self.qo'l.sort(key=lambda karta: (karta.rang.value, karta.qiymat))
    
    def __str__(self):
        return f"{self.nomi}: {self.qo'l}"
