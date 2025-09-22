Medical Representatives Database (medRepsDb)
📋 Overview
This database schema is designed to manage and track the operations of medical representatives in the pharmaceutical industry. It facilitates the monitoring of drug promotions, doctor visits, prescriptions, pharmacy orders, and expenses.

🗄️ Database Schema Description
Tables Included:
drugMarketed - Stores information about drugs being marketed

medicalRepresentative - Contains details about medical representatives

territory - Defines sales territories and assigns representatives

doctors - Stores information about healthcare professionals

pharmacy - Contains pharmacy information

promotionalMaterial - Tracks promotional materials and their costs

visits - Records visits between medical reps and doctors

orders - Tracks pharmacy orders for drugs

prescription - Records prescriptions written by doctors

expensesAllowances - Manages expenses and allowances for medical reps

🔗 Relationships
Medical Representatives are assigned to Territories

Territories contain multiple Doctors and Pharmacies

Medical Representatives use Promotional Materials

Visits connect Medical Representatives with Doctors

Orders link Pharmacies to Drugs

Prescriptions connect Doctors to Drugs

Expenses are tied to Medical Representatives

🚀 Installation
Create the database:

sql
CREATE DATABASE medRepsDb;
USE medRepsDb;
Execute the provided SQL commands to create all tables.

📊 Potential Use Cases
Track medical representative performance

Monitor drug promotion effectiveness

Analyze prescription patterns

Manage territory assignments

Track promotional material distribution

Monitor expenses and allowances

Analyze visit frequency and outcomes

🔧 Customization Notes
This schema can be extended with:

Additional indexes for performance optimization

Audit trails for data changes

User authentication and authorization tables

Reporting and analytics views

Integration with CRM systems

📝 Example Queries
Find all doctors in a specific territory:

sql
SELECT d.first_name, d.last_name, d.speciality 
FROM doctors d 
JOIN territory t ON d.territory_id = t.territory_id 
WHERE t.territoryName = 'North Region';
Calculate total expenses by medical representative:

sql
SELECT mr.first_name, mr.last_name, SUM(ea.amount) as total_expenses
FROM medicalRepresentative mr
JOIN expensesAllowances ea ON mr.mr_id = ea.mr_id
GROUP BY mr.mr_id;
Get prescription counts by drug:

sql
SELECT dm.drugName, COUNT(p.prescriptionId) as prescription_count
FROM drugMarketed dm
LEFT JOIN prescription p ON dm.drugMarketedId = p.drugMarketedId
GROUP BY dm.drugMarketedId;
📋 Data Integrity
The database maintains referential integrity through foreign key constraints, ensuring that related records across tables remain consistent.

🔄 Future Enhancements
Consider adding:

Timestamp fields for created/updated dates

Soft delete mechanisms

Historical data tracking

Advanced reporting capabilities

Integration with external data sources

📄 License
This database schema is provided as a template that can be customized for specific organizational needs.

