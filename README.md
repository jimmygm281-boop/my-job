# my-job#include <iostream>
#include <fstream>
#include <vector>
#include <string>
using namespace std;

class Person {
protected:
    string name;
    int age;
public:
    Person(const string& n, int a) : name(n), age(a) {}
    virtual ~Person() {}
    virtual void showInfo() const = 0;

    string getName() const { return name; }
    int getAge() const { return age; }
};

class Patient : public Person {
private:
    string illness;
    int id;
    double totalBill;
public:
    Patient(int _id, const string& n, int a, const string& ill)
        : Person(n, a), illness(ill), id(_id), totalBill(0.0) {}

    int getId() const { return id; }
    string getIllness() const { return illness; }
    void addBill(double amt) { totalBill += amt; }
    double getTotalBill() const { return totalBill; }

    void showInfo() const {
        cout << "Uvchtun (ID:" << id << ") - " << name
             << ", Nas:" << age
             << ", Onosh:" << illness
             << ", Tulbur:" << totalBill << "?" << endl;
    }
};

class Doctor : public Person {
private:
    string specialty;
    int empId;
    vector<string> schedule;
public:
    Doctor(int id, const string& n, int a, const string& s)
        : Person(n, a), specialty(s), empId(id) {}

    string getSpecialty() const { return specialty; }
    int getEmpId() const { return empId; }

    bool isAvailable(const string& t) const {
        for (size_t i=0;i<schedule.size();i++)
            if(schedule[i]==t) return false;
        return true;
    }
    void addBusy(const string& t){ schedule.push_back(t);}    

    void showInfo() const {
        cout << "Emch (ID:" << empId << ") - " << name
             << ", Nas:" << age
             << ", Mergejil:" << specialty << endl;
    }
};

class Treatment {
private:
    string name;
    double cost;
public:
    Treatment(const string& n, double c):name(n),cost(c){}
    string getName() const {return name;}
    double getCost() const {return cost;}
};

class Appointment {
private:
    string date, time, doctor, patient;
public:
    Appointment(const string& d,const string& t,const string& doc,const string& pat)
        :date(d),time(t),doctor(doc),patient(pat){}

    void show() const {
        cout << "Tsag: " << date << " " << time
             << " | Emch: " << doctor
             << " | Uvchtun: " << patient << endl;
    }
};

class Payment {
public:
    int pid;
    double amount;
    bool paid;
    Payment(int id,double amt):pid(id),amount(amt),paid(false){}
    void show() const {
        cout << "ID:"<<pid<<" | "<<amount<<"? | "<<(paid?"Tulsun":"Tuluugui")<<endl;
    }
};

class Hospital {
public:
    vector<Doctor*> D;
    vector<Patient*> P;
    vector<Treatment*> T;
    vector<Appointment*> A;
    vector<Payment*> Pay;

    ~Hospital(){
        for(size_t i=0;i<D.size();i++) delete D[i];
        for(size_t i=0;i<P.size();i++) delete P[i];
        for(size_t i=0;i<T.size();i++) delete T[i];
        for(size_t i=0;i<A.size();i++) delete A[i];
        for(size_t i=0;i<Pay.size();i++) delete Pay[i];
    }

    Doctor* findDoc(const string& n){
        for(size_t i=0;i<D.size();i++) if(D[i]->getName()==n) return D[i];
        return NULL;
    }
    Patient* findPat(const string& n){
        for(size_t i=0;i<P.size();i++) if(P[i]->getName()==n) return P[i];
        return NULL;
    }
    Treatment* findTr(const string& n){
        for(size_t i=0;i<T.size();i++) if(T[i]->getName()==n) return T[i];
        return NULL;
    }

    void saveToFile(){
        ofstream f("hospital_data.txt");
        f << " Emchiin negdsen medeelel\n";
        for(size_t i=0;i<D.size();i++)
            f << D[i]->getEmpId() << " " << D[i]->getName() << "\n";
        f << " Uvchtun\n";
        for(size_t i=0;i<P.size();i++)
            f << P[i]->getId() << " " << P[i]->getName() << " " << P[i]->getIllness() << "\n";
        f.close();
    }
};


int main(){
    Hospital h;
    int c;

    while(true){
        cout << "\n Emnelegiin tses\n";
        cout << "1. Emch nemeh\n";
        cout << "2. Uvchtun nemeh\n";
        cout << "3. Emchilgee nemeh\n";
        cout << "4. Tsag uguh\n";
        cout << "5. Emchilgee hiih\n";
        cout << "6. Jagsaalt harah\n";
        cout << "7. File-d hadgalah\n";
        cout << "0. Garah\n";
        cout << "Songolt: ";
        cin >> c;

        if(c==0) break;
        else if(c==1){
            int id,a; string n,s;
            cout<<"Emchiin ID:";cin>>id;
            cout<<"Ner:";cin>>n;
            cout<<"Nas:";cin>>a;
            cout<<"Mergejil:";cin>>s;
            h.D.push_back(new Doctor(id,n,a,s));
        }
        else if(c==2){
            int id,a; string n,ill;
            cout<<"Uvchtunii ID:";cin>>id;
            cout<<"Ner:";cin>>n;
            cout<<"Nas:";cin>>a;
            cout<<"Uvchin:";cin>>ill;
            h.P.push_back(new Patient(id,n,a,ill));
        }
        else if(c==3){
            string n; double cost;
            cout<<"Emchilgeenii Ner:";cin>>n;
            cout<<"Une:";cin>>cost;
            h.T.push_back(new Treatment(n,cost));
        }
        else if(c==4){
            string d,t,doc,pat;
            cout<<"Ognoo:";cin>>d;
            cout<<"Tsag:";cin>>t;
            cout<<"Emchiin ner:";cin>>doc;
            cout<<"Uvchtunii ner:";cin>>pat;

            Doctor* dc=h.findDoc(doc);
            Patient* pt=h.findPat(pat);
            if(!dc||!pt){ cout<<"Burtgel oldsongui!"<<endl; continue; }
            if(!dc->isAvailable(t)){ cout<<"Emch oldsongui!"<<endl; continue; }

            dc->addBusy(t);
            h.A.push_back(new Appointment(d,t,doc,pat));
            cout<<"Tsag amjilttai!"<<endl;
        }
        else if(c==5){
            string doc,pat,tr;
            cout<<"Emch:";cin>>doc;
            cout<<"Uvchtun:";cin>>pat;
            cout<<"Emchilgee:";cin>>tr;

            Doctor* dc=h.findDoc(doc);
            Patient* pt=h.findPat(pat);
            Treatment* tt=h.findTr(tr);

            if(!dc||!pt||!tt){ cout<<"Medeelel buruu!"<<endl; continue; }

            pt->addBill(tt->getCost());
            h.Pay.push_back(new Payment(pt->getId(),tt->getCost()));
            cout<<"Emchilgee hiigdlee!"<<endl;
        }
        else if(c==6){
            cout<<"\nEmch nar\n";
            for(size_t i=0;i<h.D.size();i++) h.D[i]->showInfo();
            cout<<"\nUvchtun\n";
            for(size_t i=0;i<h.P.size();i++) h.P[i]->showInfo();
            cout<<"\nTsaguud\n";
            for(size_t i=0;i<h.A.size();i++) h.A[i]->show();
        }
        else if(c==7){
            h.saveToFile();
            cout<<"Filed hadgallaa! (hospital_data.txt)"<<endl;
        }
    }
    return 0;
}
