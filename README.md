#include <iostream>  
#include <vector>  
#include <string>  
  
using namespace std;  
  
// Doctor structure  
struct Doctor {  
    string name;  
    string specialty;  
    string phone;  
};  
  
// Appointment structure  
struct Appointment {  
    string patientName;  
    int doctorIndex; // index in doctors vector  
    string date;  
    string time;  
};  
  
// Sample doctors  
vector<Doctor> doctors = {  
    {"Dr. Afiya Khan", "Cardiologist", "+91 8555299041"},  
    {"Dr. Asha Kapoor", "General Physician", "+91 98765 43210"},  
    {"Dr. Rohit Mehra", "Ophthalmologist", "+91 91234 56789"},  
    {"Dr. Tasnim Khan", "Pediatrician", "+91 99555 33446"},  
    {"Dr. Ahtesham Khan", "Nephrologist", "+91 9655591925"},  
    {"Dr. Vikram Singh", "Orthopedics", "+91 98123 44556"},  
    {"Dr. Mohsin Khan", "Neurologist", "+91 8555057087"},  
    {"Dr. Neha Patel", "Gynecologist", "+91 87654 32109"}  
};  
  
// Appointments storage  
vector<Appointment> appointments;  
  
// Function to display doctors  
void displayDoctors() {  
    cout << "\n--- Available Doctors ---\n";  
    for (int i = 0; i < doctors.size(); i++) {  
        cout << i + 1 << ". " << doctors[i].name  
             << " (" << doctors[i].specialty << ") - "  
             << doctors[i].phone << endl;  
    }  
}  
  
// Book an appointment  
void bookAppointment() {  
    displayDoctors();  
    int choice;  
    cout << "\nSelect doctor by number: ";  
    cin >> choice;  
    if(choice < 1 || choice > doctors.size()) {  
        cout << "Invalid choice!\n";  
        return;  
    }  
    cin.ignore(); // clear input buffer  
    string patient, date, time;  
    cout << "Enter your name: ";  
    getline(cin, patient);  
    cout << "Enter appointment date (dd-mm-yyyy): ";  
    getline(cin, date);  
    cout << "Enter appointment time (HH:MM): ";  
    getline(cin, time);  

    Appointment appt = {patient, choice - 1, date, time};  
    appointments.push_back(appt);  

    cout << "\nAppointment booked successfully!\n";  
    cout << "Doctor: " << doctors[choice - 1].name << "\n";  
    cout << "Date: " << date << ", Time: " << time << "\n";  
    cout << "Contact: " << doctors[choice - 1].phone << "\n";  
}  
  
// View all appointments  
void viewAppointments() {  
    if(appointments.empty()) {  
        cout << "\nNo appointments found.\n";  
        return;  
    }  
    cout << "\n--- Your Appointments ---\n";  
    for(int i = 0; i < appointments.size(); i++) {  
        Appointment a = appointments[i];  
        cout << i + 1 << ". Patient: " << a.patientName  
             << ", Doctor: " << doctors[a.doctorIndex].name  
             << ", Date: " << a.date  
             << ", Time: " << a.time << endl;  
    }  
}  
  
// Cancel an appointment  
void cancelAppointment() {  
    viewAppointments();  
    if(appointments.empty()) return;  

    int choice;  
    cout << "\nEnter the appointment number to cancel: ";  
    cin >> choice;  

    if(choice < 1 || choice > appointments.size()) {  
        cout << "Invalid choice!\n";  
        return;  
    }  
    appointments.erase(appointments.begin() + choice - 1);  
    cout << "Appointment cancelled successfully.\n";  
}  
  
// Main menu  
int main() {  
    int option;  
    do {  
        cout << "\n=== Doctor Appointment Scheduler ===\n";  
        cout << "1. Book Appointment\n";  
        cout << "2. View Appointments\n";  
        cout << "3. Cancel Appointment\n";  
        cout << "4. Exit\n";  
        cout << "Enter your choice: ";  
        cin >> option;  

        switch(option) {  
            case 1: bookAppointment(); break;  
            case 2: viewAppointments(); break;  
            case 3: cancelAppointment(); break;  
            case 4: cout << "Exiting... Goodbye!\n"; break;  
            default: cout << "Invalid option! Try again.\n";  
        }  
    } while(option != 4);  

    return 0;  
}
