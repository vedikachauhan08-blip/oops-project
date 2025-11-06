
#include <iostream>
#include <vector>
#include <queue>          // For Queue (DSA)
#include <unordered_map>  // For Hash Map (DSA)
#include <string>
using namespace std;

// ===================== CLASS: Person =====================
class Person {
protected:
    string id;
    string name;
    string gender;
    int age;

public:
    // Constructor to initialize person details
    Person(string i = "", string n = "", int a = 0, string g = "") {
        id = i;
        name = n;
        age = a;
        gender = g;
    }

    virtual ~Person() {}

    // Function to display basic details
    virtual void showDetails() {
        cout << "ID: " << id << endl;
        cout << "Name: " << name << endl;
        cout << "Age: " << age << endl;
        cout << "Gender: " << gender << endl;
    }

    string getId() { return id; }
    string getName() { return name; }
};

// ===================== CLASS: HealthRecord =====================
class HealthRecord {
    string bloodGroup;
    string allergies;
    string conditions;
    string medications;

public:
    HealthRecord(string bg = "", string al = "", string cond = "", string med = "") {
        bloodGroup = bg;
        allergies = al;
        conditions = cond;
        medications = med;
    }

    void showHealth() {
        cout << "Blood Group: " << bloodGroup << endl;
        cout << "Allergies: " << allergies << endl;
        cout << "Conditions: " << conditions << endl;
        cout << "Medications: " << medications << endl;
    }
};

// ===================== CLASS: EmergencyContact =====================
class EmergencyContact {
    string name;
    string relation;
    string phone;

public:
    EmergencyContact(string n = "", string r = "", string p = "") {
        name = n;
        relation = r;
        phone = p;
    }

    void showContact() {
        cout << "Emergency Contact: " << name << " (" << relation << ") - " << phone << endl;
    }
};

// ===================== CLASS: Student =====================
class Student : public Person {
    string rollNo;
    string className;
    HealthRecord health;
    EmergencyContact contact;

public:
    Student(string i = "", string n = "", int a = 0, string g = "",
            string roll = "", string cls = "", HealthRecord h = {}, EmergencyContact c = {})
        : Person(i, n, a, g), health(h), contact(c) {
        rollNo = roll;
        className = cls;
    }

    void showDetails() override {
        cout << "\n----- Student Details -----\n";
        Person::showDetails();
        cout << "Roll No: " << rollNo << endl;
        cout << "Class: " << className << endl;
        health.showHealth();
        contact.showContact();
    }
};

// ===================== CLASS: Emergency =====================
class Emergency {
    string id;
    string type;
    string severity;
    string location;
    string studentId;
    string studentName;

public:
    Emergency(string i = "", string t = "", string s = "", string loc = "", string sid = "", string sn = "") {
        id = i;
        type = t;
        severity = s;
        location = loc;
        studentId = sid;
        studentName = sn;
    }

    string getType() { return type; }
    string getLocation() { return location; }
    string getId() { return id; }

    void showEmergency() {
        cout << "\n----- Emergency Details -----\n";
        cout << "Emergency ID: " << id << endl;
        cout << "Type: " << type << endl;
        cout << "Severity: " << severity << endl;
        cout << "Location: " << location << endl;
        cout << "Reported By Student ID: " << studentId << endl;
        cout << "Student Name: " << studentName << endl;
    }
};

// ===================== CLASS: Responder (Base) =====================
class Responder : public Person {
protected:
    string role;
    string availability;
    string location;

public:
    Responder(string i = "", string n = "", int a = 0, string g = "",
              string r = "", string avail = "Available", string loc = "")
        : Person(i, n, a, g) {
        role = r;
        availability = avail;
        location = loc;
    }

    string getRole() { return role; }
    string getAvailability() { return availability; }
    void setAvailability(string a) { availability = a; }

    virtual void respond(Emergency e) = 0;

    void showDetails() override {
        cout << "Role: " << role << endl;
        cout << "Availability: " << availability << endl;
        cout << "Location: " << location << endl;
        Person::showDetails();
    }
};

// ===================== CLASS: Ambulance =====================
class Ambulance : public Responder {
public:
    Ambulance(string i, string n, int a, string g, string avail, string loc)
        : Responder(i, n, a, g, "Ambulance", avail, loc) {}

    void respond(Emergency e) override {
        cout << "\nAmbulance responding to Emergency " << e.getId()
             << " at " << e.getLocation() << endl;
    }
};

// ===================== CLASS: Nurse =====================
class Nurse : public Responder {
public:
    Nurse(string i, string n, int a, string g, string avail, string loc)
        : Responder(i, n, a, g, "Nurse", avail, loc) {}

    void respond(Emergency e) override {
        cout << "\nNurse responding to Emergency " << e.getId()
             << " at " << e.getLocation() << endl;
    }
};

// ===================== CLASS: Security =====================
class Security : public Responder {
public:
    Security(string i, string n, int a, string g, string avail, string loc)
        : Responder(i, n, a, g, "Security", avail, loc) {}

    void respond(Emergency e) override {
        cout << "\nSecurity responding to Emergency " << e.getId()
             << " at " << e.getLocation() << endl;
    }
};

// ===================== CLASS: AlertSystem (With DSA) =====================
class AlertSystem {
    unordered_map<string, Student> students;  // Hash map (DSA)
    vector<Responder*> responders;            // Vector for responders
    queue<Emergency> emergencyQueue;          // Queue (DSA)

public:
    // Add student
    void addStudent(Student s) {
        students[s.getId()] = s;
        cout << "\nStudent added successfully!\n";
    }

    // View all students
    void viewStudents() {
        if (students.empty()) {
            cout << "\nNo students found.\n";
            return;
        }
        cout << "\n===== STUDENT LIST =====\n";
        for (auto it = students.begin(); it != students.end(); ++it) {
            it->second.showDetails();
        }
    }

    // Add responder
    void addResponder(Responder *r) {
        responders.push_back(r);
        cout << "\nResponder added successfully!\n";
    }

    // View all responders
    void viewResponders() {
        if (responders.empty()) {
            cout << "\nNo responders found.\n";
            return;
        }
        cout << "\n===== RESPONDER LIST =====\n";
        for (int i = 0; i < responders.size(); i++) {
            responders[i]->showDetails();
            cout << "-----------------------------\n";
        }
    }

    // Find available responder by type
    Responder* findAvailable(string type) {
        for (int i = 0; i < responders.size(); i++) {
            if (responders[i]->getRole() == type && responders[i]->getAvailability() == "Available") {
                return responders[i];
            }
        }
        return NULL;
    }

    // Report new emergency
    void reportEmergency(Emergency e) {
        emergencyQueue.push(e);
        cout << "\nEmergency added to queue successfully.\n";
    }

    // Handle next emergency (FIFO order)
    void handleNextEmergency() {
        if (emergencyQueue.empty()) {
            cout << "\nNo emergencies to handle.\n";
            return;
        }

        Emergency e = emergencyQueue.front();
        emergencyQueue.pop();

        cout << "\n===== Handling Emergency =====\n";
        e.showEmergency();
        assignResponder(e);
    }

    // Assign responder to an emergency
    void assignResponder(Emergency e) {
        Responder *r = NULL;

        if (e.getType() == "Medical")
            r = findAvailable("Ambulance");
        else if (e.getType() == "Health")
            r = findAvailable("Nurse");
        else
            r = findAvailable("Security");

        if (r != NULL) {
            r->setAvailability("Busy");
            r->respond(e);
            cout << "Responder has completed the emergency task.\n";
            r->setAvailability("Available"); // make responder free again
        } else {
            cout << "\nNo responder available for this emergency type.\n";
        }
    }

    // Create a new emergency interactively
    void createEmergency() {
        string id, type, severity, location, sid;

        cout << "\nEnter Emergency ID: ";
        getline(cin, id);
        cout << "Enter Type (Medical/Health/Security): ";
        getline(cin, type);
        cout << "Enter Severity (Low/Medium/High): ";
        getline(cin, severity);
        cout << "Enter Location: ";
        getline(cin, location);
        cout << "Enter Reporting Student ID: ";
        getline(cin, sid);

        if (students.find(sid) == students.end()) {
            cout << "\nStudent not found! Please add student first.\n";
            return;
        }

        string studentName = students[sid].getName();
        Emergency e(id, type, severity, location, sid, studentName);
        reportEmergency(e);
    }
};

// ===================== MAIN FUNCTION =====================
int main() {
    AlertSystem system;
    int choice;

    cout << "---------------------------------------------\n";
    cout << "   SMART CAMPUS HEALTH & SAFETY SYSTEM\n";
    cout << "---------------------------------------------\n";

    while (true) {
        cout << "\n1. Add Student";
        cout << "\n2. View Students";
        cout << "\n3. Add Responder";
        cout << "\n4. View Responders";
        cout << "\n5. Report Emergency";
        cout << "\n6. Handle Next Emergency";
        cout << "\n7. Exit";
        cout << "\nEnter your choice: ";
        cin >> choice;
        cin.ignore();

        if (choice == 1) {
            string id, name, gender, cls, bg, al, cond, med;
            string pname, rel, ph;
            int age;

            cout << "\nEnter Student ID: ";
            getline(cin, id);
            cout << "Enter Name: ";
            getline(cin, name);
            cout << "Enter Age: ";
            cin >> age;
            cin.ignore();
            cout << "Enter Gender: ";
            getline(cin, gender);
            cout << "Enter Class: ";
            getline(cin, cls);
            cout << "Enter Blood Group: ";
            getline(cin, bg);
            cout << "Enter Allergies: ";
            getline(cin, al);
            cout << "Enter Conditions: ";
            getline(cin, cond);
            cout << "Enter Medications: ";
            getline(cin, med);
            cout << "Enter Parent Name: ";
            getline(cin, pname);
            cout << "Enter Relation: ";
            getline(cin, rel);
            cout << "Enter Phone: ";
            getline(cin, ph);

            HealthRecord h(bg, al, cond, med);
            EmergencyContact ec(pname, rel, ph);
            Student s(id, name, age, gender, id, cls, h, ec);
            system.addStudent(s);
        }

        else if (choice == 2)
            system.viewStudents();

        else if (choice == 3) {
            string id, name, gender, role, avail, loc;
            int age;

            cout << "\nEnter Responder ID: ";
            getline(cin, id);
            cout << "Enter Name: ";
            getline(cin, name);
            cout << "Enter Age: ";
            cin >> age;
            cin.ignore();
            cout << "Enter Gender: ";
            getline(cin, gender);
            cout << "Enter Role (Ambulance/Nurse/Security): ";
            getline(cin, role);
            cout << "Enter Availability (Available/Busy): ";
            getline(cin, avail);
            cout << "Enter Location: ";
            getline(cin, loc);

            if (role == "Ambulance")
                system.addResponder(new Ambulance(id, name, age, gender, avail, loc));
            else if (role == "Nurse")
                system.addResponder(new Nurse(id, name, age, gender, avail, loc));
            else
                system.addResponder(new Security(id, name, age, gender, avail, loc));
        }

        else if (choice == 4)
            system.viewResponders();

        else if (choice == 5)
            system.createEmergency();

        else if (choice == 6)
            system.handleNextEmergency();

        else if (choice == 7) {
            cout << "\nExiting the system. Stay Safe!\n";
            break;
        }

        else
            cout << "\nInvalid choice. Try again.\n";
    }

    return 0;
}
