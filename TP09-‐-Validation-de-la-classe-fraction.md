## Vidéo : 


https://ephec-my.sharepoint.com/:f:/r/personal/he202305_students_ephec_be/Documents/TLCA?csf=1&web=1&e=uckl0A

## Tableau Excel :

[TestFractionTableau.xlsx](https://github.com/Chicagolil/RepositoryPersoDev2/files/13661952/TestFractionTableau.xlsx)


## Classe Fraction :

```python
import pydoc
from math import gcd


class Fraction:
    """Classe qui représente une fraction et des opérations qu'on peut lui opérationner

    Auteur : Lilian Devroye
    Date : Novembre 2023
    Cette classe permet des manipulations et opérations sur les fractions
    """

    def __init__(self, num: int = 0, den: int = 1) :
        """Construit la fraction avec un numérateur et dénominateur

        PRE : 'num' entier, 'den' est un entier non nul
         POST : crée une fraction représentée sous forme simplifiée ->  PGCD, les attributs sont privés
                si l'un des nombres est négatif, le signe négatif est ramené au numérateur
        RAISES : ZeroDivisionError si 'den' est nul -> on arrête tout
        """
        if den == 0:
            raise ZeroDivisionError("\nLe dénominateur est zéro, t'as cassé tout l'univers ")

        if (num < 0 and den < 0) or (den < 0):
            num, den = -num, -den

        PGDC = gcd(abs(num), abs(den))
        self.__num = num // PGDC  # // division entière -> précaution pour ne pas obtenir de flottant , même si c'est le PGDC
        self.__den = den // PGDC

    @property
    def numerateur(self):
        """
        Getter pour le numérateur
        PRE:/
        POST : Renvoie le numérateur de la fraction

        """
        return self.__num

    @property
    def denominateur(self):
        """
        Getter pour le dénominateur
        PRE : /
        POST : Renvoie le dénominateur de la fraction

        """
        return self.__den

    # ------------------ Textual representations ------------------

    def __str__(self):
        """Renvoie une répresentation textuelle  de la fraction simplifiée

        PRE : /
        POST : Renvoie une représentation textuelle réduite de la fraction
        et renvoie le num si den==1
        """
        if self.__den == 1:
            return str(self.__num)
        return f'{self.__num}/{self.__den}'

    def as_mixed_number(self):
        """Retourne une représentation textuelle de la fraction sous forme de nombre mixte

        Un nombre mixe est une somme d'un entier et d'une fraction
        PRE : /
        POST : Renvoie la représentation textuelle sous forme de nombre mixte de la fraction réduite
                si par hasard il n'y a pas de reste, tqt on gère
        """
        partieEntier = self.__num // self.__den
        reste = self.__num % self.__den
        if reste == 0:
            return str(partieEntier)
        elif abs(self.__num / self.__den) < 1:
            return f'{reste}/{self.__den}'

        return f'{partieEntier} + {reste}/{self.__den}'

    # ------------------ Operators overloading ------------------

    def __add__(self, other):
        """surcharge l'opérateur + pour les fractions

         PRE : 'other' est une instance de Fraction
         POST : Renvoie une nouvelle fraction représentant la somme des deux fractions
         """
        nveauNum = self.__num * other.__den + self.__den * other.__num
        nveauDen = self.__den * other.__den
        return Fraction(nveauNum, nveauDen)

    def __sub__(self, other):
        """surcharge l'opérateur - pour les fractions
        PRE : 'other' est une instance de Fraction
        POST : Renvoie une nouvelle fraction représentant la différence des deux fractions
        """
        nveauNum = self.__num * other.__den - self.__den * other.__num
        nveauDen = self.__den * other.__den
        return Fraction(nveauNum, nveauDen)

    def __mul__(self, other):
        """surcharge l'opérateur *  pour les fractions

               PRE : 'other' est une instance de Fraction
               POST : Renvoie une nouvelle fraction représentant la multiplication des deux fractions
               """

        nveauNum = self.__num * other.__num
        nveauDen = self.__den * other.__den
        return Fraction(nveauNum, nveauDen)

    def __truediv__(self, other):
        """Surcharge l'opérateur / pour les frations

        PRE : 'other' est une instance de Fraction et 'other' n'est pas une fraction nulle
        POST : Renvoie une nouvelle fraction représentant la division des deux fractions
        RAISES : ZeroDivisionError si other est nul
        """
        if other.__num == 0:
            raise ZeroDivisionError("La division par zéro n'est pas autorisée.")
        nveauNum = self.__num * other.__den
        nveauDen = self.__den * other.__num
        return Fraction(nveauNum, nveauDen)

    def __pow__(self, power):
        """Surcharge l'opérateur ** pour les fractions

        PRE : 'other ' est un entier
        POST : Renvoie une nouvelle fraction représentant la puissance de la fraction
        """
        nveauNum = self.__num ** power
        nveauDen = self.__den ** power
        return Fraction(nveauNum, nveauDen)

    def __eq__(self, other):
        """Surcharge de l'opérateur == pour les fractions

        PRE : 'other' est une instance de Fraction
        POST : Renvoie True si les deux fractions sont équivalentes , False sinon

        """
        return self.__num == other.__num and self.__den == other.__den

    def __float__(self):
        """Retourne la valeur décimale de la fraction

        PRE : /
        POST : Renvoie la valeur décimale de la fraction
        """
        return round(self.__num / self.__den,2)

    # ------------------ Properties checking  ------------------

    def is_zero(self):
        """Vérifie si valeur de la fraction est 0

        POST : Renvoie True si la fraction est nulle, False sinon
        """
        return self.__num == 0

    def is_integer(self):
        """Vérifie si la fraction est un entier entier


        POST : Renvoie True si la fraction est un entier, False sinon
        """
        return self.__num / self.__den == int(self.__num / self.__den)

    def is_proper(self):
        """Vérifie si la valeur absolue de la fraction est < 1

        POST : Renvoie True si la fraction est propre, False sinon
        """
        return abs(self.__num) < abs(self.__den)

    def is_unit(self):
        """Vérifie si le numérateur de la fraction est 1 dans sa forme simplfiée


        POST : Renvoie True si le numérateur est 1, False sinon
        """
        return self.__num == 1

    def is_adjacent_to(self, other):
        """Vérifie si deux fractions diffèrent d'une fraction unitaire

        Deux fractions sont adjacentes si la valeur absolue de leur différence est une fraction unitaire

        POST : Renvoie True si les deux fractions sont adjacentes, False sinon
        """
        diff = abs(self.__num * other.__den - other.__num * self.__den)
        return diff == 1

if __name__=='__main__':
    pydoc.writedoc(Fraction)
````
*** 
## Test unitaires : 

```python 
from Fraction import Fraction
import unittest
import coverage


class onVaLaTesterCteFraction(unittest.TestCase):

    def testCreationFraction(self):
        fraction = Fraction(3, 4)
        fraction1 = Fraction(2, 4)
        fraction2 = Fraction(1, -3)
        fraction3 = Fraction(-3, -4)
        fraction4 = Fraction(0, 1)
        fraction5 = Fraction(4, 2)
        self.assertEqual(fraction.numerateur, 3)
        self.assertEqual(fraction.denominateur, 4)
        with self.assertRaises(ZeroDivisionError):
            Fraction(1, 0)
        self.assertEqual(fraction1.numerateur, 1)
        self.assertEqual(fraction1.denominateur, 2)
        self.assertEqual(fraction2.numerateur, -1)
        self.assertEqual(fraction2.denominateur, 3)
        self.assertEqual(fraction3.numerateur, 3)
        self.assertEqual(fraction3.denominateur, 4)
        self.assertEqual(fraction4.numerateur, 0)
        self.assertEqual(fraction4.denominateur, 1)
        self.assertEqual(fraction5.numerateur, 2)
        self.assertEqual(fraction5.denominateur, 1)
    def testRepresentationTextuelle(self):
        fraction1 = Fraction(5, 2)
        fraction2 = Fraction(3, 4)
        fraction3 = Fraction(4, 2)
        fraction4 = Fraction(1, -2)
        # __str__
        self.assertEqual(str(fraction1), '5/2')
        self.assertEqual(str(fraction2), '3/4')
        self.assertEqual(str(fraction3), '2')
        self.assertEqual(str(fraction4), '-1/2')
        # as_mixed_number
        self.assertEqual(fraction1.as_mixed_number(), '2 + 1/2')
        self.assertEqual(fraction2.as_mixed_number(), '3/4')
        self.assertEqual(str(fraction3), '2')
        self.assertEqual(str(fraction4), '-1/2')

    def testOperationsMathematiques(self):
        fraction1 = Fraction(3, 4)
        fraction2 = Fraction(2, 3)
        fraction3 = Fraction(1, -3)
        fraction4 = Fraction(0, 1)
        fraction5 = Fraction(0, 4)
        fraction6 = Fraction(4, 2)
        fraction7 = Fraction(9, 3)
        fraction8 = Fraction(-4, 2)
        fraction9 = Fraction(-9,3)
        # __add__
        resultatAddition = fraction1 + fraction2
        self.assertEqual(resultatAddition.numerateur, 17)
        self.assertEqual(resultatAddition.denominateur, 12)
        resultatAddition1 = fraction1 + fraction3
        self.assertEqual(resultatAddition1.numerateur, 5)
        self.assertEqual(resultatAddition1.denominateur, 12)
        resultatAddition2 = fraction2 + fraction4
        self.assertEqual(resultatAddition2.numerateur, 2)
        self.assertEqual(resultatAddition2.denominateur, 3)
        resultatAddition3 = fraction4 + fraction5
        self.assertEqual(resultatAddition3.numerateur, 0)
        self.assertEqual(resultatAddition3.denominateur, 1)
        resultatAddition4 = fraction6 + fraction7
        self.assertEqual(resultatAddition4.numerateur, 5)
        self.assertEqual(resultatAddition4.denominateur, 1)

        # __sub__
        resultatSoustraction = fraction1 - fraction2
        self.assertEqual(resultatSoustraction.numerateur, 1)
        self.assertEqual(resultatSoustraction.denominateur, 12)
        resultatSoustraction1 = fraction1 - fraction3
        self.assertEqual(resultatSoustraction1.numerateur, 13)
        self.assertEqual(resultatSoustraction1.denominateur, 12)
        resultatSoustraction2 = fraction2 - fraction4
        self.assertEqual(resultatSoustraction2.numerateur, 2)
        self.assertEqual(resultatSoustraction2.denominateur, 3)
        resultatSoustraction3 = fraction4 - fraction5
        self.assertEqual(resultatSoustraction3.numerateur, 0)
        self.assertEqual(resultatSoustraction3.denominateur, 1)
        resultatSoustraction4 = fraction8 - fraction9
        self.assertEqual(resultatSoustraction4.numerateur, 1)
        self.assertEqual(resultatSoustraction4.denominateur, 1)
        # __mul__
        resultatMultiplication = fraction1 * fraction2
        self.assertEqual(resultatMultiplication.numerateur, 1)
        self.assertEqual(resultatMultiplication.denominateur, 2)
        resultatMultiplication1 = fraction6 * fraction3
        self.assertEqual(resultatMultiplication1.numerateur, -2)
        self.assertEqual(resultatMultiplication1.denominateur, 3)
        resultatMultiplication2 = fraction3 * fraction9
        self.assertEqual(resultatMultiplication2.numerateur, 1)
        self.assertEqual(resultatMultiplication2.denominateur, 1)
        resultatMultiplication3 = fraction1 * fraction4
        self.assertEqual(resultatMultiplication3.numerateur, 0)
        self.assertEqual(resultatMultiplication3.denominateur, 1)
        resultatMultiplication4 = fraction6 * fraction7
        self.assertEqual(resultatMultiplication4.numerateur, 6)
        self.assertEqual(resultatMultiplication4.denominateur, 1)

        # __truediv__
        resultatDivision = fraction1 / fraction2
        self.assertEqual(resultatDivision.numerateur, 9)
        self.assertEqual(resultatDivision.denominateur, 8)
        resultatDivision1 = fraction1 / fraction3
        self.assertEqual(resultatDivision1.numerateur, -9)
        self.assertEqual(resultatDivision1.denominateur, 4)
        resultatDivision2 = fraction8 / fraction3
        self.assertEqual(resultatDivision2.numerateur, 6)
        self.assertEqual(resultatDivision2.denominateur, 1)
        with self.assertRaises(ZeroDivisionError):
            fraction6 / fraction4

        resultatDivision3 = fraction4 / fraction7
        self.assertEqual(resultatDivision3.numerateur, 0)
        self.assertEqual(resultatDivision3.denominateur, 1)


        # __pow__
        resultatPuissance = fraction1 ** 2
        self.assertEqual(resultatPuissance.numerateur, 9)
        self.assertEqual(resultatPuissance.denominateur, 16)
        resultatPuissance1 = fraction3 ** 2
        self.assertEqual(resultatPuissance1.numerateur, 1)
        self.assertEqual(resultatPuissance1.denominateur, 9)
        resultatPuissance2 = fraction1 ** 1
        self.assertEqual(resultatPuissance2.numerateur, 3)
        self.assertEqual(resultatPuissance2.denominateur, 4)
        resultatPuissance3 = fraction1 ** 0
        self.assertEqual(resultatPuissance3.numerateur, 1)
        self.assertEqual(resultatPuissance3.denominateur, 1)

        # __eq__
        self.assertTrue(fraction1 == fraction1)
        self.assertFalse(fraction8 == fraction6)


    def testProprietesFraction(self):
        fraction1 = Fraction(3, 4)
        fraction2 = Fraction(4, 3)
        fraction3 = Fraction(5, 1)
        fraction4 = Fraction(0, 1)
        fraction5 = Fraction(1, 1)

        # is_zero
        self.assertFalse(fraction1.is_zero())
        self.assertTrue(fraction4.is_zero())

        # is_integer
        self.assertFalse(fraction1.is_integer())
        self.assertTrue(fraction3.is_integer())

        # is_proper
        self.assertTrue(fraction1.is_proper())
        self.assertFalse(fraction2.is_proper())

        # is_unit
        self.assertFalse(fraction1.is_unit())
        self.assertTrue(fraction5.is_unit())

        # is_adjacent_to
        self.assertFalse(fraction1.is_adjacent_to(Fraction(7, 4)))
        self.assertTrue(fraction1.is_adjacent_to(Fraction(2, 3)))

    def testConversionEnDecimal(self):
        fraction = Fraction(3, 4)
        fraction1 = Fraction(4,2)
        fraction2 = Fraction(-1,3)
        fraction3 = Fraction(-9,3)
        self.assertEqual(float(fraction), 0.75)
        self.assertEqual(float(fraction1), 2)
        self.assertEqual(float(fraction2), -0.33)
        self.assertEqual(float(fraction3), -3)



if __name__ == '__main__':
    cov = coverage.Coverage()
    cov.start()
    unittest.main(argv=['first-arg-is-ignored'], exit=False)
    cov.stop()
    cov.report()





"""commentaires : 

____________________________________________________________________________________________________________________________________________________________________________________________________________________
erreur trouvée et corrigé dans as_mixed_number (gère désormais le cas ou la fraction est plus petite que 1)  :


          partieEntier = self.__num // self.__den
                reste = self.__num % self.__den
                if reste == 0:
                    return str(partieEntier)

                return f'{partieEntier} + {reste}/{self.__den}'

    remplacé par


          partieEntier = self.__num // self.__den
                reste = self.__num % self.__den
                if reste == 0:
                    return str(partieEntier)
                elif abs(self.__num / self.__den) < 1:
                    return f'{reste}/{self.__den}'

                return f'{partieEntier} + {reste}/{self.__den}'

___________________________________________________________________________________________________________________________________________________________________________________________________________                
erreur trouvée et corrgée dans __add__ (erreur entre paranthèses) :
        nveauNum = self.__num * other.__den + self.__den * (self.__num)
                nveauDen = self.__den * other.__den
                return Fraction(nveauNum,nveauDen)

    remplacé par :

        nveauNum = self.__num * other.__den + self.__den * (other.__num)
                nveauDen = self.__den * other.__den
                return Fraction(nveauNum,nveauDen)

_____________________________________________________________________________________________________________________________________________________________________________________________________________
erreur trouvée et corrigée dans __sub__ : exactement la même qu'au dessus -> un self.num au lieu d'un other.num
_____________________________________________________________________________________________________________________________________________________________________________________________________________

différentes fautes de frappes dans l'écriture des tests -> un True au lieu d'un False, etc...
"""

"""

```
***
## Coverage (librairie coverage): 

![TP09_Coverage](https://github.com/Chicagolil/RepositoryPersoDev2/assets/147921049/44f26184-3fe9-41ce-b14a-d9d8534a905c)



