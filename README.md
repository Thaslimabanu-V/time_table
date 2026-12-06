# Ex04 Time Table
# Date:06.12.26
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Saveetha Engineering College Timetable</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 12px;
    font-family: Arial, sans-serif;
    background: #eef4fb;
    color: #203047;
}

.page {
    max-width: 1500px;
    margin: auto;
}

.banner {
    height: 125px;
    background: white;
    border-radius: 10px;
    overflow: hidden;
    margin-bottom: 12px;
    display: flex;
    justify-content: center;
    align-items: center;
}

.banner img {
    width: 100%;
    height: 100%;
    object-fit: contain;
    display: block;
}

h1 {
    text-align: center;
    color: #12345a;
    margin: 10px 0 5px;
    font-size: clamp(20px, 2.5vw, 28px);
}

.subtitle {
    text-align: center;
    color: #64748b;
    font-size: 13px;
    margin: 0 0 14px;
}

.table-wrap {
    background: white;
    padding: 8px;
    border-radius: 10px;
    overflow-x: auto;
    box-shadow: 0 4px 15px #00000010;
}

table {
    width: 100%;
    min-width: 750px;
    border-collapse: collapse;
    table-layout: fixed;
}

th, td {
    border: 1px solid #d6e0eb;
    padding: 15px 7px;
    text-align: center;
    font-size: 12px;
    line-height: 1.4;
    overflow-wrap: anywhere;
}

thead th {
    background: #12345a;
    color: white;
}

tbody th {
    background: #e5effa;
    color: #12345a;
    width: 85px;
}

td.subject {
    background: #dff0ff;
    color: #164d79;
    font-weight: bold;
}

td.free {
    background: #f7f9fc;
    color: #8492a6;
    border-style: dashed;
}

/* Corrected BREAK column styling */
th.break,
td.break {
    background: #fff0d2;
    color: #87550c;
    font-weight: bold;
    writing-mode: vertical-rl;
    letter-spacing: 2px;
    padding: 8px 4px;
    width: 45px;
}

/* Legend */
.legend {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 12px;
    font-size: 11px;
}

.legend span {
    padding: 7px 10px;
    border-radius: 5px;
}

.class-key {
    background: #dff0ff;
}

.free-key {
    background: #f7f9fc;
    border: 1px dashed #b7c3d0;
}

.break-key {
    background: #fff0d2;
}

footer {
    text-align: center;
    color: #64748b;
    font-size: 11px;
    margin-top: 12px;
}

/* Mobile responsive design */
@media (max-width: 700px) {
    body {
        padding: 5px;
    }

    .banner {
        height: 90px;
    }

    .table-wrap {
        padding: 3px;
    }

    th, td {
        padding: 9px 4px;
        font-size: 10px;
    }
}

/* Print settings */
@media print {
    @page {
        size: landscape;
        margin: 6mm;
    }

    body {
        padding: 0;
        background: white;
    }

    .banner {
        height: 90px;
    }

    .table-wrap {
        box-shadow: none;
    }

    table {
        min-width: 0;
    }

    th, td {
        font-size: 10px;
        padding: 8px 3px;
    }
}
</style>
</head>

<body>

<main class="page">

    <!-- College Banner -->
    <header class="banner">
        <img src="LOGO.jpeg" alt="Saveetha Engineering College">
    </header>

    <!-- Timetable Heading -->
    <h1>WEEKLY CLASS TIMETABLE</h1>

    <p class="subtitle">
        Saveetha Engineering College | Academic Year 2026–2027
    </p>

    <!-- Timetable -->
    <section class="table-wrap">

        <table>

            <thead>
                <tr>
                    <th>DAY</th>
                    <th>8:00–9:30 AM</th>
                    <th>9:45–11:15 AM</th>
                    <th class="break">BREAK</th>
                    <th>1:15–2:45 PM</th>
                    <th>3:00–4:30 PM</th>
                </tr>
            </thead>

            <tbody>

                <tr>
                    <th>MONDAY</th>
                    <td class="subject">Cryptography</td>
                    <td class="subject">Web</td>
                    <td class="break" rowspan="6">
                        BREAK · 11:15 AM–1:15 PM
                    </td>
                    <td class="free">FREE SLOT</td>
                    <td class="subject">Cloud</td>
                </tr>

                <tr>
                    <th>TUESDAY</th>
                    <td class="subject">Cryptography</td>
                    <td class="subject">Web</td>
                    <td class="subject">Web</td>
                    <td class="free">FREE SLOT</td>
                </tr>

                <tr>
                    <th>WEDNESDAY</th>
                    <td class="subject">Cryptography</td>
                    <td class="subject">Python</td>
                    <td class="free">FREE SLOT</td>
                    <td class="subject">Cloud</td>
                </tr>

                <tr>
                    <th>THURSDAY</th>
                    <td class="free">FREE SLOT</td>
                    <td class="subject">Python</td>
                    <td class="free">FREE SLOT</td>
                    <td class="subject">Cloud</td>
                </tr>

                <tr>
                    <th>FRIDAY</th>
                    <td class="subject">Cryptography</td>
                    <td class="subject">Python</td>
                    <td class="subject">Cloud</td>
                    <td class="free">FREE SLOT</td>
                </tr>

                <tr>
                    <th>SATURDAY</th>
                    <td class="subject">Web</td>
                    <td class="free">FREE SLOT</td>
                    <td class="free">FREE SLOT</td>
                    <td class="subject">Python</td>
                </tr>

                <tr>
                    <th>SUNDAY</th>
                    <td class="free">NO SESSION</td>
                    <td class="free">NO SESSION</td>
                    <td class="break">HOLIDAY</td>
                    <td class="free">NO SESSION</td>
                    <td class="free">NO SESSION</td>
                </tr>

            </tbody>

        </table>

        <!-- Legend -->
        <div class="legend">
            <span class="class-key">Scheduled Class</span>
            <span class="free-key">Free Slot</span>
            <span class="break-key">Break</span>
        </div>

    </section>

    <!-- Footer -->
    <footer>
        Saveetha Engineering College | Weekly Timetable
    </footer>

</main>

</body>
</html>

```
# OUTPUT

![alt text](image.png)

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
