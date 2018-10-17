### Authentication
   - ##### Signup: `POST: /api/v1/user/signup` { fullname, phone, class, password }
   - ##### Signin `POST: /api/v1/user/signin` { phone, password }
   - ##### Create Admin `POST: /api/v1/user/admin` { fullname, email, password }
   - ##### Get All Users `GET: /api/v1/users`
   - ##### Get One User `GET: /api/v1/user/id/:id`
   - ##### Login admin `GET: /api/v1/user/admin/signin` { email, password }

### Subjects
   - ##### Create subject: `POST: /api/v1/subject` { name, class }
   - ##### Get All Subjects: `GET: /api/v1/subjects`
   - ##### Get All Subjects by class: `GET: /api/v1/subject/class/:class`
   - ##### Add User Subjects `POST: /api/v1/user/subject` { subjects(Array) }
   - ##### Get User Subjects `GET: /api/v1/user/subjects`