#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#define ADMIN_PASS "city123"
#define MAX_PARK 5
#define RATE_PER_HOUR 20
/* ---------- Structures ---------- */
struct Citizen {
int id;
char name[30];
int age;
char area[20];
char phone[12];
};
struct Complaint {
int no;
int citizenId;
char category[20];
char desc[60];
int status; /* 0 = Pending, 1 = Resolved */
};
struct Bus {
int route;
char from[20];
char to[20];
int stops;
float farePerStop;
};
struct Parking {
char vehicle[15];
int entryHour;
int occupied;
};
/* ---------- Global data ---------- */
struct Bus buses[5] = {
{101, "Secunderabad", "HitechCity", 12, 3.0}, {102, "Kukatpally", "Charminar", 15, 2.5}, {103, "Nizampet", "Uppal", 18, 2.5}, {104, "Miyapur", "LBNagar", 20, 2.0}, {105, "Ameerpet", "Airport", 14, 3.5}
};
struct Parking slots[MAX_PARK];
char *services[6][2] = {
{"Police", "100"}, {"Fire Station", "101"}, {"Ambulance", "108"}, {"National Emergency", "112"}, {"Women Helpline", "181"}, {"Electricity Complaints", "1912"}
};
char *zones[4][3] = {
{"Zone A", "Nizampet, Pragathi Nagar", "Monday & Thursday"}, {"Zone B", "Kukatpally, KPHB", "Tuesday & Friday"},
{"Zone C", "Miyapur, Bachupally", "Wednesday & Saturday"}, {"Zone D", "Ameerpet, SR Nagar", "Monday & Friday"}
};
char *violations[4][2] = {
{"Signal Jumping", "1000"}, {"No Helmet", "500"}, {"Over Speeding", "1500"}, {"Wrong Parking", "300"}
};
/* ---------- Input helpers ---------- */
void readLine(char *prompt, char *buf, int size) {
printf("%s", prompt);
if (fgets(buf, size, stdin) == NULL) {
buf[0] = '\0';
return;
}
buf[strcspn(buf, "\n")] = '\0';
}
int readInt(char *prompt) {
char line[30];
int n;
while (1) {
readLine(prompt, line, sizeof(line));
if (sscanf(line, "%d", &n) == 1)
return n;
printf("Invalid input. Please enter a number.\n");
}
}
float readFloat(char *prompt) {
char line[30];
float n;
while (1) {
readLine(prompt, line, sizeof(line));
if (sscanf(line, "%f", &n) == 1 && n >= 0)
return n;
printf("Invalid input. Please enter a positive number.\n");
}
}
void pause_screen() {
char tmp[10];
readLine("\nPress ENTER to continue...", tmp, sizeof(tmp));
}
/* recursive validation: every character must be a digit */
int isAllDigits(char *s) {
if (*s == '\0')
return 1;
if (*s < '0' || *s > '9')
return 0;
return isAllDigits(s + 1);
}
/* ---------- Login ---------- */
int login() {
char pass[30];
int attempts;
printf("=============================================\n");
printf(" SMART CITY MANAGEMENT SYSTEM\n");
printf("=============================================\n");
for (attempts = 1; attempts <= 3; attempts++) {
readLine("Enter Admin Password: ", pass, sizeof(pass));
if (strcmp(pass, ADMIN_PASS) == 0) {
printf("\nLogin Successful. Welcome, Administrator!\n");
return 1;
}
printf("Wrong password. Attempts left: %d\n", 3 - attempts);
}
printf("\nToo many failed attempts. Access Denied.\n");
return 0;
}
/* ===================================================== MODULE 1 : CITIZEN MANAGEMENT ===================================================== */
int nextCitizenId() {
struct Citizen c;
int max = 1000;
FILE *fp = fopen("citizens.dat", "rb");
if (fp == NULL)
return max + 1;
while (fread(&c, sizeof(c), 1, fp) == 1)
if (c.id > max)
max = c.id;
fclose(fp);
return max + 1;
}
void addCitizen() {
struct Citizen c;
FILE *fp;
c.id = nextCitizenId();
readLine("Enter Name: ", c.name, sizeof(c.name));
c.age = readInt("Enter Age: ");
if (c.age < 1 || c.age > 120) {
printf("\nInvalid Age. Record not added.\n");
return;
}
readLine("Enter Area: ", c.area, sizeof(c.area));
readLine("Enter Phone (10 digits): ", c.phone, sizeof(c.phone));
if (strlen(c.phone) != 10 || !isAllDigits(c.phone)) {
printf("\nInvalid Phone Number. Record not added.\n");
return;
}
fp = fopen("citizens.dat", "ab");
if (fp == NULL) {
printf("\nFile Error\n");
return;
}
fwrite(&c, sizeof(c), 1, fp);
fclose(fp);
printf("\nCitizen Registered Successfully. Citizen ID = %d\n", c.id);
}
void viewCitizens() {
struct Citizen c;
int count = 0;
FILE *fp = fopen("citizens.dat", "rb");
if (fp == NULL) {
printf("\nNo Citizen Records Found\n");
return;
}
printf("\n%-6s %-20s %-4s %-18s %-10s\n", "ID", "Name", "Age", "Area", "Phone");
printf("---------------------------------------------------------------\n");
while (fread(&c, sizeof(c), 1, fp) == 1) {
printf("%-6d %-20s %-4d %-18s %-10s\n", c.id, c.name, c.age, c.area, c.phone);
count++;
}
fclose(fp);
if (count == 0)
printf("No Citizen Records Found\n");
else
printf("---------------------------------------------------------------\nTotal Citizens: %d\n", count);
}
void searchCitizen() {
struct Citizen c;
int id, found = 0;
FILE *fp = fopen("citizens.dat", "rb");
if (fp == NULL) {
printf("\nNo Citizen Records Found\n");
return;
}
id = readInt("Enter Citizen ID to search: ");
while (fread(&c, sizeof(c), 1, fp) == 1) {
if (c.id == id) {
printf("\nRecord Found\n");
printf("ID : %d\nName : %s\nAge : %d\nArea : %s\nPhone : %s\n", c.id, c.name, c.age, c.area, c.phone);
found = 1;
break;
}
}
fclose(fp);
if (!found)
printf("\nCitizen ID %d Not Found\n", id);
}
void deleteCitizen() {
struct Citizen c;
int id, found = 0;
FILE *fp = fopen("citizens.dat", "rb");
FILE *tmp;
if (fp == NULL) {
printf("\nNo Citizen Records Found\n");
return;
}
tmp = fopen("temp.dat", "wb");
id = readInt("Enter Citizen ID to delete: ");
while (fread(&c, sizeof(c), 1, fp) == 1) {
if (c.id == id)
found = 1;
else
fwrite(&c, sizeof(c), 1, tmp);
}
fclose(fp);
fclose(tmp);
remove("citizens.dat");
rename("temp.dat", "citizens.dat");
if (found)
printf("\nCitizen ID %d Deleted Successfully\n", id);
else
printf("\nCitizen ID %d Not Found\n", id);
}
void citizenMenu() {
int ch;
do {
printf("\n--- CITIZEN MANAGEMENT ---\n");
printf("1. Register Citizen\n2. View All Citizens\n3. Search Citizen\n");
printf("4. Delete Citizen\n5. Back\n");
ch = readInt("Enter Choice: ");
switch (ch) {
case 1: addCitizen(); break;
case 2: viewCitizens(); break;
case 3: searchCitizen(); break;
case 4: deleteCitizen(); break;
case 5: break;
default: printf("\nInvalid Choice\n");
}
} while (ch != 5);
}
/* ===================================================== MODULE 2 : UTILITY BILLING (ELECTRICITY & WATER) ===================================================== */
float electricityBill(int units) {
float amt;
if (units <= 100)
amt = units * 3.0;
else if (units <= 200)
amt = 100 * 3.0 + (units - 100) * 5.0;
else
amt = 100 * 3.0 + 100 * 5.0 + (units - 200) * 7.0;
return amt + 50; /* fixed charge */
}
float waterBill(int kl) {
float amt;
if (kl <= 10)
amt = kl * 10.0;
else if (kl <= 20)
amt = 10 * 10.0 + (kl - 10) * 15.0;
else
amt = 10 * 10.0 + 10 * 15.0 + (kl - 20) * 25.0;
return amt + 30; /* fixed charge */
}
void saveBill(int id, char *type, int used, float amt) {
FILE *fp = fopen("bills.txt", "a");
if (fp == NULL)
return;
fprintf(fp, "%d %s %d %.2f\n", id, type, used, amt);
fclose(fp);
}
void billingMenu() {
int ch, id, used;
float amt;
do {
printf("\n--- UTILITY BILLING ---\n");
printf("1. Electricity Bill\n2. Water Bill\n3. View Billing History\n4. Back\n");
ch = readInt("Enter Choice: ");
if (ch == 1 || ch == 2) {
id = readInt("Enter Citizen ID: ");
if (ch == 1) used = readInt("Enter Units Consumed (kWh): ");
else used = readInt("Enter Water Used (kilolitres): ");
if (used < 0) {
printf("\nInvalid Reading\n");
continue;
}
amt = (ch == 1) ? electricityBill(used) : waterBill(used);
printf("\n-------- BILL --------\nCitizen ID : %d\n", id);
printf("%s : %d\nTotal Bill : Rs. %.2f\n----------------------\n", ch == 1 ? "Units " : "Kilolitres", used, amt);
saveBill(id, ch == 1 ? "Electricity" : "Water", used, amt);
} else if (ch == 3) {
char type[20];
FILE *fp = fopen("bills.txt", "r");
if (fp == NULL) {
printf("\nNo Billing History\n");
continue;
}
printf("\n%-6s %-12s %-6s %-10s\n", "ID", "Type", "Used", "Amount");
while (fscanf(fp, "%d %s %d %f", &id, type, &used, &amt) == 4)
printf("%-6d %-12s %-6d Rs.%.2f\n", id, type, used, amt);
fclose(fp);
} else if (ch != 4)
printf("\nInvalid Choice\n");
} while (ch != 4);
}
/* ===================================================== MODULE 3 : PUBLIC TRANSPORT ===================================================== */
void showRoutes() {
int i;
printf("\n%-6s %-14s %-12s %-6s %-8s\n", "Route", "From", "To", "Stops", "Fare/Stop");
printf("----------------------------------------------------\n");
for (i = 0; i < 5; i++)
printf("%-6d %-14s %-12s %-6d Rs.%.2f\n", buses[i].route, buses[i].from, buses[i].to, buses[i].stops, buses[i].farePerStop);
}
void busFare() {
int r, i, stops, pax, found = -1;
float fare;
r = readInt("Enter Route Number: ");
for (i = 0; i < 5; i++)
if (buses[i].route == r)
found = i;
if (found == -1) {
printf("\nRoute Not Found\n");
return;
}
stops = readInt("Enter Number of Stops To Travel: ");
if (stops < 1 || stops > buses[found].stops) {
printf("\nInvalid Stops. This route has only %d stops.\n", buses[found].stops);
return;
}
pax = readInt("Enter Number of Passengers: ");
if (pax < 1) {
printf("\nInvalid Passenger Count\n");
return;
}
fare = stops * buses[found].farePerStop;
if (fare < 5)
fare = 5; /* minimum fare */
printf("\nRoute %d (%s to %s)\nFare per passenger: Rs. %.2f\nTotal Fare: Rs. %.2f\n", r, buses[found].from, buses[found].to, fare, fare * pax);
}
void transportMenu() {
int ch;
do {
printf("\n--- PUBLIC TRANSPORT ---\n");
printf("1. View Bus Routes\n2. Calculate Fare\n3. Back\n");
ch = readInt("Enter Choice: ");
switch (ch) {
case 1: showRoutes(); break;
case 2: busFare(); break;
case 3: break;
default: printf("\nInvalid Choice\n");
}
} while (ch != 3);
}
/* ===================================================== MODULE 4 : COMPLAINT MANAGEMENT ===================================================== */
int nextComplaintNo() {
struct Complaint c;
int max = 0;
FILE *fp = fopen("complaints.dat", "rb");
if (fp == NULL)
return 1;
while (fread(&c, sizeof(c), 1, fp) == 1)
if (c.no > max)
max = c.no;
fclose(fp);
return max + 1;
}
void registerComplaint() {
struct Complaint c;
int ch;
FILE *fp;
c.no = nextComplaintNo();
c.citizenId = readInt("Enter Citizen ID: ");
printf("1. Water 2. Electricity 3. Road 4. Garbage\n");
ch = readInt("Select Category: ");
if (ch < 1 || ch > 4) {
printf("\nInvalid Category\n");
return;
}
strcpy(c.category, ch == 1 ? "Water" : ch == 2 ? "Electricity" : ch == 3 ? "Road" : "Garbage");
readLine("Describe the problem: ", c.desc, sizeof(c.desc));
c.status = 0;
fp = fopen("complaints.dat", "ab");
if (fp == NULL) {
printf("\nFile Error\n");
return;
}
fwrite(&c, sizeof(c), 1, fp);
fclose(fp);
printf("\nComplaint Registered. Complaint No = %d\n", c.no);
}
void viewComplaints() {
struct Complaint c;
int count = 0;
FILE *fp = fopen("complaints.dat", "rb");
if (fp == NULL) {
printf("\nNo Complaints Found\n");
return;
}
printf("\n%-4s %-6s %-12s %-38s %-9s\n", "No", "CitID", "Category", "Description", "Status");
printf("------------------------------------------------------------------------------\n");
while (fread(&c, sizeof(c), 1, fp) == 1) {
printf("%-4d %-6d %-12s %-38s %-9s\n", c.no, c.citizenId, c.category, c.desc, c.status ? "Resolved" : "Pending");
count++;
}
fclose(fp);
if (count == 0)
printf("No Complaints Found\n");
}
void resolveComplaint() {
struct Complaint c;
int no, found = 0;
FILE *fp = fopen("complaints.dat", "rb+");
if (fp == NULL) {
printf("\nNo Complaints Found\n");
return;
}
no = readInt("Enter Complaint No to resolve: ");
while (fread(&c, sizeof(c), 1, fp) == 1) {
if (c.no == no) {
found = 1;
if (c.status == 1)
printf("\nComplaint Already Resolved\n");
else {
c.status = 1;
fseek(fp, -(long)sizeof(c), SEEK_CUR);
fwrite(&c, sizeof(c), 1, fp);
printf("\nComplaint %d Marked As Resolved\n", no);
}
break;
}
}
fclose(fp);
if (!found)
printf("\nComplaint No %d Not Found\n", no);
}
void complaintMenu() {
int ch;
do {
printf("\n--- COMPLAINT MANAGEMENT ---\n");
printf("1. Register Complaint\n2. View Complaints\n3. Resolve Complaint\n4. Back\n");
ch = readInt("Enter Choice: ");
switch (ch) {
case 1: registerComplaint(); break;
case 2: viewComplaints(); break;
case 3: resolveComplaint(); break;
case 4: break;
default: printf("\nInvalid Choice\n");
}
} while (ch != 4);
}
/* ===================================================== MODULE 5 : SMART PARKING ===================================================== */
void showSlots() {
int i;
printf("\nSlot Status Vehicle\n---------------------------\n");
for (i = 0; i < MAX_PARK; i++)
printf("%-5d %-11s %s\n", i + 1, slots[i].occupied ? "Occupied" : "Free", slots[i].occupied ? slots[i].vehicle : "-");
}
void parkVehicle() {
int i, hr;
char v[15];
for (i = 0; i < MAX_PARK; i++)
if (!slots[i].occupied)
break;
if (i == MAX_PARK) {
printf("\nParking Full\n");
return;
}
readLine("Enter Vehicle Number: ", v, sizeof(v));
hr = readInt("Enter Entry Hour (0-23): ");
if (hr < 0 || hr > 23) {
printf("\nInvalid Hour\n");
return;
}
strcpy(slots[i].vehicle, v);
slots[i].entryHour = hr;
slots[i].occupied = 1;
printf("\nVehicle %s Parked At Slot %d\n", v, i + 1);
}
void removeVehicle() {
int s, out, hrs;
s = readInt("Enter Slot Number: ");
if (s < 1 || s > MAX_PARK) {
printf("\nInvalid Slot\n");
return;
}
if (!slots[s - 1].occupied) {
printf("\nSlot Is Already Empty\n");
return;
}
out = readInt("Enter Exit Hour (0-23): ");
if (out < slots[s - 1].entryHour || out > 23) {
printf("\nInvalid Exit Hour\n");
return;
}
hrs = out - slots[s - 1].entryHour;
if (hrs == 0)
hrs = 1;
printf("\nVehicle %s Exited. Hours: %d Parking Fee: Rs. %d\n", slots[s - 1].vehicle, hrs, hrs * RATE_PER_HOUR);
slots[s - 1].occupied = 0;
}
void parkingMenu() {
int ch;
do {
printf("\n--- SMART PARKING ---\n");
printf("1. View Slots\n2. Park Vehicle\n3. Remove Vehicle\n4. Back\n");
ch = readInt("Enter Choice: ");
switch (ch) {
case 1: showSlots(); break;
case 2: parkVehicle(); break;
case 3: removeVehicle(); break;
case 4: break;
default: printf("\nInvalid Choice\n");
}
} while (ch != 4);
}
/* ===================================================== MODULE 6 : TRAFFIC CHALLAN ===================================================== */
void issueChallan() {
char v[15];
int ch, amt;
FILE *fp;
int i;
readLine("Enter Vehicle Number: ", v, sizeof(v));
if (strlen(v) == 0) {
printf("\nVehicle Number Required\n");
return;
}
printf("\n");
for (i = 0; i < 4; i++)
printf("%d. %-16s Rs. %s\n", i + 1, violations[i][0], violations[i][1]);
ch = readInt("Select Violation: ");
if (ch < 1 || ch > 4) {
printf("\nInvalid Violation\n");
return;
}
amt = atoi(violations[ch - 1][1]);
fp = fopen("fines.txt", "a");
if (fp == NULL) {
printf("\nFile Error\n");
return;
}
fprintf(fp, "%s %d\n", v, amt);
fclose(fp);
printf("\nChallan Issued To %s For %s. Fine: Rs. %d\n", v, violations[ch - 1][0], amt);
}
void viewChallans() {
char v[15];
int amt, total = 0, count = 0;
FILE *fp = fopen("fines.txt", "r");
if (fp == NULL) {
printf("\nNo Challans Issued\n");
return;
}
printf("\n%-15s %-8s\n----------------------\n", "Vehicle", "Fine");
while (fscanf(fp, "%s %d", v, &amt) == 2) {
printf("%-15s Rs.%d\n", v, amt);
total += amt;
count++;
}
fclose(fp);
printf("----------------------\nChallans: %d Total Fine: Rs. %d\n", count, total);
}
void trafficMenu() {
int ch;
do {
printf("\n--- TRAFFIC MANAGEMENT ---\n");
printf("1. Issue Challan\n2. View Challans\n3. Back\n");
ch = readInt("Enter Choice: ");
switch (ch) {
case 1: issueChallan(); break;
case 2: viewChallans(); break;
case 3: break;
default: printf("\nInvalid Choice\n");
}
} while (ch != 3);
}
/* ===================================================== MODULE 7 : EMERGENCY SERVICES & WASTE COLLECTION ===================================================== */
void emergencyServices() {
int i;
printf("\n--- EMERGENCY SERVICES ---\n");
for (i = 0; i < 6; i++)
printf("%-24s : %s\n", services[i][0], services[i][1]);
}
void wasteSchedule() {
int i;
printf("\n--- WASTE COLLECTION SCHEDULE ---\n");
printf("%-8s %-28s %-22s\n", "Zone", "Areas", "Collection Days");
printf("----------------------------------------------------------\n");
for (i = 0; i < 4; i++)
printf("%-8s %-28s %-22s\n", zones[i][0], zones[i][1], zones[i][2]);
}
/* ===================================================== MODULE 8 : CITY STATISTICS ===================================================== */
void cityStats() {
struct Citizen c;
struct Complaint k;
FILE *fp;
int citizens = 0, pending = 0, resolved = 0, parked = 0, i;
fp = fopen("citizens.dat", "rb");
if (fp != NULL) {
while (fread(&c, sizeof(c), 1, fp) == 1)
citizens++;
fclose(fp);
}
fp = fopen("complaints.dat", "rb");
if (fp != NULL) {
while (fread(&k, sizeof(k), 1, fp) == 1) {
if (k.status) resolved++;
else pending++;
}
fclose(fp);
}
for (i = 0; i < MAX_PARK; i++)
if (slots[i].occupied)
parked++;
printf("\n--- CITY STATISTICS ---\n");
printf("Registered Citizens : %d\n", citizens);
printf("Complaints Pending : %d\n", pending);
printf("Complaints Resolved : %d\n", resolved);
printf("Parking Slots In Use : %d / %d\n", parked, MAX_PARK);
}
/* ---------- MAIN ---------- */
int main() {
int ch;
if (!login())
return 0;
while (1) {
printf("\n=============================================\n");
printf(" SMART CITY MANAGEMENT SYSTEM\n");
printf("=============================================\n");
printf("1. Citizen Management\n");
printf("2. Utility Billing (Electricity / Water)\n");
printf("3. Public Transport\n");
printf("4. Complaint Management\n");
printf("5. Smart Parking\n");
printf("6. Traffic Management\n");
printf("7. Emergency Services\n");
printf("8. Waste Collection Schedule\n");
printf("9. City Statistics\n");
printf("10. Exit\n");
ch = readInt("\nEnter Choice: ");
switch (ch) {
case 1: citizenMenu(); break;
case 2: billingMenu(); break;
case 3: transportMenu(); break;
case 4: complaintMenu(); break;
case 5: parkingMenu(); break;
case 6: trafficMenu(); break;
case 7: emergencyServices(); pause_screen(); break;
case 8: wasteSchedule(); pause_screen(); break;
case 9: cityStats(); pause_screen(); break;
case 10: printf("\nThank You For Using Smart City Management System\n");
return 0;
default: printf("\nInvalid Choice\n");
}
}
}
