1. ServiceNow Access Control App

A custom scoped ServiceNow application built to practice and demonstrate real-world role-based security, Access Control Lists (ACLs), and Before Query Business Rules using an **Employee Details** table.

----------------------------------

2. What This Project Does

In most companies, sensitive employee data like salaries and personal details need strict visibility rules depending on who is logged in. I built this app to enforce access across three different roles on a custom **Employee Details** table (`x_1106311_access_0_employee_details`):

* **Helpdesk (`Helpdesk Role`):** Can view and edit only her own employee record (like phone or address), and can view her own salary as read-only—but cannot change it or see anyone else's record.
* **Manager (`Abc Manager`):** Can view and edit records for himself and anyone in his own department, while the **Salary** field stays completely hidden for everyone.
* **HR (`ABC HR`):** Has full access to view, create, edit, and delete all employee records across the company, including viewing and updating everyone's salary.

------------------------

3. How It Was Built

* **Scoped Application (`x_1106311_access_0`):** Created a custom application and table (`Employee Details`) with reference fields linking to `sys_user` and `cmn_department`.
* **Table-Level ACLs (`-- None --`):** Configured `read`, `write`, `create`, and `delete` rules using scoped `GlideRecord` scripts to check the logged-in user's ID and department before granting row access.
* **Field-Level ACLs (`.salary`):** Locked down the `Salary` column separately so HR has full read/write access, Helpdesk has read-only access to her own salary, and Managers cannot see the field at all.
* **Before Query Business Rule:** Added a `before` query rule (`Restrict Employee Details Visibility`) so unauthorized records are filtered out at the database level—removing the default *"Security constraints"* banner at the bottom of list views.

------------------------------

4. How to Test It

1. Import the app into a ServiceNow Personal Developer Instance (PDI) using **Studio > Import From Source Control**.
2. Assign the three roles (`Helpdesk Role`, `Abc Manager`, `ABC HR`) to three test users on `sys_user`, making sure their **Department** fields are filled in.
3. Add a few sample records to **Employee Details** across different departments.
4. Use **Impersonate User** to switch between the three personas and verify list visibility, form editing, and `Salary` field permissions.
