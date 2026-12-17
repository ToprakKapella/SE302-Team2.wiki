# Exam Scheduler – Team 2 (SE302, Section 2)

Exam Scheduler is a Windows desktop application that creates an exam schedule for a university exam period.
It reads two files – the classrooms with their capacities and the students registered to each course – and
assigns every course a day, a slot and a classroom so that:

- no student has two exams in consecutive slots of a day,
- no student has more than two exams on a day,
- no student has two exams at the same time,
- no classroom holds two exams at the same time,
- every classroom is large enough for its exam, and every course gets exactly one exam.

If no such schedule exists, the program explains why and how many days are needed at least.

## Download and install
1. Open **Releases** (right side of the repository page) and download `ExamScheduler-1.0.exe`.
2. Double-click it and follow the steps. Java and JavaFX are included; nothing else has to be installed.
3. Start **ExamScheduler** from the Start menu.

## Quick start
1. *File > Import classrooms...* → `sampleData_AllClassroomsAndTheirCapacities.csv`
2. *File > Import registrations...* → `sampleData_AllAttendanceLists.csv`
3. *Schedule* tab: Days 10, Slots per day 4, press *Generate*.
4. *Views* tab: by classroom, by student, by course or by day.

The sample files are in the folder `exam-scheduler/sampleData` of the repository. *Help > Help contents* in the
program explains the file formats, editing, the optional goals and the error messages.

## Documents
- Requirements document: `docs/M1_RequirementsDocument/` (Milestone 1)
- Design document: `docs/M2_DesignDocument/SE302_DesignDocument_2_2.pdf` (Milestone 2)

## Source code and build
Java 17, JavaFX 21, no build tool. See `exam-scheduler/README.md`. Every push of a tag `v*` builds the installer
with GitHub Actions and attaches it to the release.

## Team
Toprak Ege Güldoğan · Elif Eylül Tütüncü · Arda Korkmaz · Arda Baran Günhan · Gökberk Erken
