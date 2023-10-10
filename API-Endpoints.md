## Authentication
```js 
mkToken(login, password)
``` 
- Authenticate Librus Synergia User / Get Token

## Grades API
```js
getGrades()
getGradesAverages()
getGradesCategoriesAverages()
getGradesCategories()
getGradesComments()
getGradesScales()
getGradesTypes()
getGradesUnpreparednessPerSemesterAndSubject()
```

## Point Grades API
```js
getPointGrades()
getPointGradesCategories()
getPointGradesDictionaries()
getPointGradesAverages()
getPointGradesStudentsAverages()
getPointGradesCategoriesAverages()
```

## Behaviour Grades API
```js
getBehaviourGrades()
getBehaviourGradesTypes()
getBehaviourGradesPoints()
getBehaviourGradesPointsCategories()
getBehaviourGradesPointsComments()
getBehaviourGradesSystemProposal()
```

## Lessons API
```js
getLessons()
getAttendances()
getAttendancesTypes()
getAttendancesLessonsStatistics(id)
getAttendancesFilledByTeacher(id="")
getCalendar(id="")
getCalendarSubstitutions(id="")
getHomeWorks()
getHomeWorksCategories(id="")
getTimetables()
getTimetablesDate(arg)
getTimetablesNext()
getTimetablesPrev()
getSubstitutions()
getSubjects()
getTeacherFreeDays()
getLuckyNumber()
```

## School API
```js
getSchool()
getClassrooms()
getVirtualClasses()
getSchoolNotices()
getRealizationsTypesOfDays()
getRealizationsTypesOfClasses()
```

## Class API
```js
getClassFreeDays()
getClasses()
getClassesCrossedOutStudents()
```

## Other Endpoints
```js
getMe()
getNotificationCenter()
getColors()
getUsers()
getAPI(endpoint)
```

## Librus Endpoints
```js
getHelp() // For Synergia
getEndpoints() // All Endpoints
getWhatsNew() // Changes after update
```