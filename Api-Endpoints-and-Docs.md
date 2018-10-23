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

### TextBooks
   - ##### Upload Book: `PUT: /api/v1/upload` header - { x-access-token: jwt token}, body:{book: pdf file, title: book-title, subject: book-subject, class: book-class, isPublished: boolean, isFree: boolean, thumbnailUrl }

   - ##### Get One Book `GET: /api/v1/textbook/id/:id` header - { x-access-token: jwt-token }

   - ##### Get Books for a class `GET: /api/v1/class/:class` header - { x-access-token: jwt-token }

   - ##### Get Books By subject `GET: /api/v1/subject/:subject` header - { x-access-token: jwt-token }

### Notes
   - ##### Create note `POST: /api/v1/note` header - { x-access-token: jwt-token }, body - { title, content }, query - { topicId }

   - ##### Get all User Notes `GET: /api/v1/notes` header - { x-access-token: jwt-token }

   - ##### Get all notes by topic  `GET: /api/V1/notes/topic/:topicId` header - { x-access-token: jwt-token }