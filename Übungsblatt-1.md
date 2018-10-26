Aufgabe 4



    public class Adresse {  
        private String strasse;  
        private int hausnummer;  
        private String plz;  
        private String ort;  
    }



    public class Geschäftskunde extends Kunde {  
        private String firmenname;   
        private Adresse domizilAdresse;  
    }



    public class Konto {
        private String bezeichnung;
        private Kunde zeichnungsberechtigter;
        public double saldo() {
            return Geldbetrag;
        }
        public void einzahlen(double eingehenderBetrag, double Geldbetrag) {
        }   
    }


    public abstract class Kunde {
        private Konto konto;
    }


    public class Privatkunde extends Kunde {
        private String vorname;
        private String nachname;
        private Adresse postAdresse;
    }

auch zu finden unter [sweIhm-ws2018-19/skillproject-fr-22/UML/Aufgabe_4.java](sweIhm-ws2018-19/skillproject-fr-22/UML/Aufgabe_4.java)