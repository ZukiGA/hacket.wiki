<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}--></style>

Route | Request Method | Request Body | Response Body | Errors
-- | -- | -- | -- | --
/tutor/ | GET | None | List: {user: {unique_identifieris_tutoris_tuteeis_tutor}registration_numberemailnamecompleted_hoursschedules: [{periodday_weekhour}]subjects: [{subject}]} |  
/tutee/ | GET | None | List: {user: {unique_identifieris_tutoris_tuteeis_tutor}registration_numberemailname} |  
/tutee/ | POST | {user: {passwordconfirm_password}registration_numberemailname} | {user: {unique_identifieris_tutoris_tuteeis_tutor}registration_numberemailname} | Code error 400:{email: ["Tutor with this email already exists.","Must be a valid tec email.","This field may not be blank."],name: ["Name must be valid."],password: ["Passwords do not match.","This password is too short. It must contain at least 8 characters.","This password is entirely numeric."]
/tutor/ | POST | {user: {passwordconfirm_password}registration_numberemailnameschedules: [{periodday_weekhour}]subjects: [{subject}]} | {user: {unique_identifieris_tutoris_tuteeis_tutor}registration_numberemailnamecompleted_hoursschedules: [{periodday_weekhour}]subjects: [{subject}]} | Code error 400:{email: ["Tutor with this email already exists.","Must be a valid tec email.","This field may not be blank."],name: ["Name must be valid."],password: ["Passwords do not match.","This password is too short. It must contain at least 8 characters.","This password is entirely numeric."]
/tutor/:id | DELETE | None | {user: {unique_identifieris_tutoris_tuteeis_tutor}registration_numberemailnamecompleted_hoursschedules: [{periodday_weekhour}]subjects: [{subject}]} |  
/tutee/:id | DELETE | None | {user: {unique_identifieris_tutoris_tuteeis_tutor}registration_numberemailname} |  
/subject/ | POST | {codenamesemester} |   |  
/subject/ | GET | None | List: {codenamesemester} |  
/subject/:id | GET | None | {codenamesemester} |  
/login/ | POST | {usernamepassword} | {usertokenmessage} | Code error 400:{username: ["Username does not exist."]password: ["Incorrect password."]}
/changepassword/ | POST | {email} | None |  

