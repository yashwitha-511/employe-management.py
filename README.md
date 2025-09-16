# employe-management.py
class Employee:
    def __init__(self, employee_id, name, department, salary):
        self.employee_id = employee_id
        self.name = name
        self.department = department
        self.salary = salary
    
    def __str__(self):
        return f"ID: {self.employee_id} | Name: {self.name} | Department: {self.department} | Salary: {self.salary}"


class EmployeeManagementSystem:
    def __init__(self):
        self.employees = []
    
    def add_employee(self, employee):
        self.employees.append(employee)
        print(f"Employee {employee.name} added successfully!")
    
    def view_employees(self):
        if not self.employees:
            print("No employees found.")
        else:
            print("\nEmployee Records:")
            for employee in self.employees:
                print(employee)
    
    def delete_employee(self, employee_id):
        for employee in self.employees:
            if employee.employee_id == employee_id:
                self.employees.remove(employee)
                print(f"Employee ID {employee_id} removed successfully!")
                return
        print(f"Employee ID {employee_id} not found!")
    
    def search_employee(self, employee_id):
        for employee in self.employees:
            if employee.employee_id == employee_id:
                print(f"Employee Found: {employee}")
                return
        print(f"Employee ID {employee_id} not found!")


def main():
    system = EmployeeManagementSystem()
    
    while True:
        print("\nEmployee Management System")
        print("1. Add Employee")
        print("2. View Employees")
        print("3. Delete Employee")
        print("4. Search Employee by ID")
        print("5. Exit")
        
        choice = input("Enter your choice: ")
        
        if choice == "1":
            emp_id = input("Enter Employee ID: ")
            name = input("Enter Employee Name: ")
            department = input("Enter Department: ")
            salary = float(input("Enter Salary: "))
            
            employee = Employee(emp_id, name, department, salary)
            system.add_employee_
