EX-08 Student Slot Schedule using Bootstrap

AIM:

Design a responsive, visually appealing student slot Timetable/Schedule using Bootstrap.

DESIGN STEPS:

Step 1:
Clone the repository from GitHub.

Step 2:
Create a Django project.

Step 3:
Create a New App under the Django project.

Step 4:
Add the Bootstrap CDN link inside the <head> section.

Step 5:
Insert a table element with Bootstrap table classes.

Step 6:
Construct the complete table.

Step 7:
Add a header/footer displaying copyright information.

Step 8:
Publish the website on localhost.

PROGRAM :
~~~~

<!DOCTYPE html>
<html>
<head>
    <title>Student Slot Schedule</title>

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
    rel="stylesheet">
</head>

<body class="bg-light">

    <div class="container mt-5">

        <h2 class="text-center text-primary mb-4">
            Student Slot Schedule
        </h2>

        <table class="table table-bordered table-striped table-hover text-center">

            <thead class="table-dark">
                <tr>
                    <th>S.No</th>
                    <th>Student Name</th>
                    <th>Register Number</th>
                    <th>Time Slot</th>
                    <th>Subject</th>
                    <th>Faculty</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td>1</td>
                    <td>Arun</td>
                    <td>101</td>
                    <td>9:00 - 10:00 AM</td>
                    <td>HTML</td>
                    <td>Mr. Kumar</td>
                </tr>

                <tr>
                    <td>2</td>
                    <td>Priya</td>
                    <td>102</td>
                    <td>10:00 - 11:00 AM</td>
                    <td>JavaScript</td>
                    <td>Ms. Anitha</td>
                </tr>

                <tr>
                    <td>3</td>
                    <td>Rahul</td>
                    <td>103</td>
                    <td>11:00 - 12:00 PM</td>
                    <td>Python</td>
                    <td>Mr. Ravi</td>
                </tr>

                <tr>
                    <td>4</td>
                    <td>Divya</td>
                    <td>104</td>
                    <td>1:00 - 2:00 PM</td>
                    <td>Database</td>
                    <td>Ms. Priya</td>
                </tr>
            </tbody>

        </table>

    </div>

</body>
</html>
~~~~

OUTPUT:
<img width="945" height="383" alt="Screenshot 2026-12-17 230114" src="https://github.com/user-attachments/assets/feb89921-92f6-41ac-889b-9b9d91275978" />


RESULT:
A responsive, visually appealing student slot Timetable/Schedule web page using Bootstrap was designed successfully.
