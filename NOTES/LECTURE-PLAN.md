# 1. Hospital Model

> Start with https://kitt.lewagon.com/db

1. Create `doctors` table
  - `first_name`
  - `last_name`
2. Create `interns` table
  - `first_name`
  - `last_name`
3. Each doctor has many interns.
  - We should create a `doctor_id` foreign key in the `interns` table.
  - Click `doctors` > `id` > `Create foreign key` > Click `interns`
  - Rename `id_doctors` to `doctor_id` following **ActiveRecord** convention.

![alt text](include/image.png)

# 2. Initialize Project

```ruby
git clone lewagon/active-record-boilerplate livecode
cd livecode
rm -rf .git
bundle install
```

See list of rake tasks:

```
rake -T
```

Initialize database, will create `./db/development.sqlite3`:

```ruby
rake db:create
```

# 3. Begin Writing Migrations

> **Question**:  Which table should we create first, `doctors` or `interns`?

## 3a. Create Doctors Table

Create migration file:

```ruby
TIMESTAMP=`rake db:timestamp`
touch db/migrate/${TIMESTAMP}_create_doctors.rb
```

```ruby
class CreateDoctors < ActiveRecord::Migration[7.0]
  def change
    create_table :doctors do |t|
      t.string :first_name
      t.string :last_name
      t.timestamps(null: false)
    end
  end
end
```

## 3b. Create Interns Table, with Foreign Key

```ruby
TIMESTAMP=`rake db:timestamp`
touch db/migrate/${TIMESTAMP}_create_interns.rb
```

We include a foreign key reference to the `doctors` table, and `ActiveRecord` will automatically set the column name `doctor_id`.

```ruby
class CreateInterns < ActiveRecord::Migration[7.0]
  def change
    create_table :interns do |t|
      t.string :first_name
      t.string :last_name
      t.references :doctor, foreign_key: true
      t.timestamps(null: false)
    end
  end
end
```

## 3c. Run the Migrations

We can run the migrations and see all the SQL code that ActiveRecord generated for us!

```bash
rake db:migrate
```

## 4. Create Models for `Doctor` and `Intern`

```ruby
# app/models/doctor.rb
class Doctor < ActiveRecord::Base
  has_many :interns
end
```

```ruby
# app/models/intern.rb
class Intern < ActiveRecord::Base
  belongs_to :doctor
end
```

## 5. Create and store data!

### 5a. Create a Doctor!

In `irb`:

```ruby
load "config/application.rb"
```

```ruby
> house = Doctor.new(first_name: "Gregory", last_name: "House")
#<Doctor:0x00007a852319c580
 id: nil,
 first_name: "Gregory",
 last_name: "House",
 created_at: nil,
 updated_at: nil>
```

```sql
> house.save

TRANSACTION (0.1ms)  begin transaction
  Doctor Create (1.1ms)  INSERT INTO "doctors" ("first_name", "last_name", "created_at", "updated_at") VALUES (?, ?, ?, ?) RETURNING "id"  [["first_name", "Gregory"], ["last_name", "House"], ["created_at", "2025-10-23 08:53:43.225690"], ["updated_at", "2025-10-23 08:53:43.225690"]]
  TRANSACTION (0.1ms)  commit transaction
```

```ruby
> pp house
#<Doctor:0x00007a852319c580
 id: 1,
 first_name: "Gregory",
 last_name: "House",
 created_at: 2025-10-23 08:53:43.22569 UTC,
 updated_at: 2025-10-23 08:53:43.22569 UTC>
```

### 5b. Create an Intern!

```ruby
> alison = Intern.new(first_name: "Alison", last_name: "Cameron")
> pp alison

#<Intern:0x00007a85231d6e10
 id: nil,
 first_name: "Alison",
 last_name: "Cameron",
 doctor_id: nil,
 created_at: nil,
 updated_at: nil>
```

To say that `Dr. House` is Alison's doctor:

``` ruby
❌ alison.doctor_id = house.id
✅ alison.doctor    = house    # ActiveRecord manages IDs for us!
```

Create another intern:

```ruby
doug = Intern.new(first_name: "Doug", last_name: "Berkley")
doug.save
```

### 5c. List all Interns

```ruby
> pp Intern.all

[#<Intern:0x00007a85231b7bc8
  id: 1,
  first_name: "Alison",
  last_name: "Cameron",
  doctor_id: 1,
  created_at: 2025-10-23 09:03:58.659383 UTC,
  updated_at: 2025-10-23 09:07:32.068867 UTC>,
 #<Intern:0x00007a85231b7a88
  id: 2,
  first_name: "Doug",
  last_name: "Berkley",
  doctor_id: 1,
  created_at: 2025-10-23 09:07:39.565021 UTC,
  updated_at: 2025-10-23 09:07:39.565021 UTC>]
```

After making the association, we can do:

```ruby
> pp alison.doctor
> pp house.interns
```

# 6. Model Patients and Consultations

The relationship between patients and doctors is **many-to-many**.

* A single patient can have **many** doctors.
* Each doctor has **many** patients.

So, we use an intermediate `consultations` table to record connections between doctors and patients.

## 6a. Schema Editor

1. Add table `patients`

2. Add table `consultations`
  - foreign key `doctor_id`
  - foreign key `patient_id`

![alt text](include/image-1.png)

## Question:  Should we create `patients` or `consultations` first?

## 6b. Migration:  Patients Table

```bash
TIMESTAMP=`rake db:timestamp`
touch db/migrate/${TIMESTAMP}_create_patients.rb
```

```ruby
class CreatePatients < ActiveRecord::Migration[7.0]
  def change
    create_table :patients do |t|
      t.string :first_name
      t.string :last_name
      t.timestamps
    end
  end
end
```

## 6c. Migration:  Consultations Table

```bash
TIMESTAMP=`rake db:timestamp`
touch db/migrate/${TIMESTAMP}_create_consultations.rb
```

```ruby
class CreateConsultations < ActiveRecord::Migration[7.0]
  def change
    create_table :consultations do |t|
      t.references :doctor, foreign_key: true
      t.references :patient, foreign_key: true
      t.timestamps null: false
    end
  end
end
```

### 6d. Run Migrations

```bash
rake db:migrate
```

# 7. Create Models for `Patient` and `Consultation`

```ruby
class Patient < ActiveRecord::Base
  has_many :consultations
end

class Doctor < ActiveRecord::Base
  has_many :interns
  has_many :consultations
end

class Consultation < ActiveRecord::Base
  belongs_to :doctor
  belongs_to :patient
end
```

# 8. Create Patients, Try Out Associations!

Create Patients

```ruby
bugsBunny = Patient.new(first_name: "Bugs", last_name: "Bunny")
bugsBunny.save

rogerRabbit = Patient.new(first_name: "Roger", last_name: "Rabbit")
rogerRabbit.save
```

Create Consultations

```ruby
house = Doctor.last

flu = Consultation.new
flu.patient = bugsBunny
flu.doctor = house
flu.save

brokenLeg = Consultation.new
brokenLeg.patient = rogerRabbit
brokenLeg.doctor = house
brokenLeg.save
```

View Associations

```ruby
pp Consultation.all
pp bugsBunny.consultations
pp house.consultations

brokenLeg.patient.first_name
flu.patient.last_name

flu.doctor.first_name
```

# 9. Retrieve Patients for a Given Doctor?

Manually:

```ruby
house_patients = house.consultations.map do |consultation|
  consultation.patient
end

pp house_patients
```

**A separate query is executed with every call to `.patient()`**!  This is not very efficient!  Thankfully `ActiveRecord` is here to help!

```ruby
class Doctor < ActiveRecord::Base
  has_many :interns
  has_many :consultations

  # called a "join query"
  has_many :patients, through: :consultations
end
```

This allows us to call `.patients` on the doctor!

```ruby
house = Doctor.last
house.patients
```

Behind the scenes it does an `INNER JOIN`:

```ruby
SELECT "patients".*
FROM "patients"
INNER JOIN "consultations"
  ON "patients"."id" = "consultations"."patient_id"
WHERE "consultations"."doctor_id" = ?
LIMIT ?  [["doctor_id", 1], ["LIMIT", 11]]
```

# 10. Slides:  More Migration Examples

* Adding / Removing a Column
* Adding a Foreign Key
* Validations

# 11. Validation:  Every Doctor MUST Have a Last Name

```ruby
class Doctor < ActiveRecord::Base
  has_many :interns
  has_many :consultations

  has_many :patients, through: :consultations

  # ensures that last_name is not nil
  validates :last_name, presence: true
end
```

This prevents us from writing invalid instances to the database:

```ruby
irb
> load "config/application.rb"
> drPepper = Doctor.new(first_name: "Doctor")
> drPepper
#<Doctor:0x000079ee0817e808
 id: nil,
 first_name: "Doctor",
 last_name: nil,
 created_at: nil,
 updated_at: nil>
```

Let's try to write this invalid instance to the database:

```ruby
# a return value of `false` means the instance failed to save!!!
> drPepper.save
=> false
> drPepper.errors.messages
=> {:last_name=>["can't be blank"]}
```

Let's fix the mistake:

```ruby
> drPepper.last_name = "Pepper"
> drPepper.valid?
=> true
> drPepper.save
=> true
```

# 12. Validation:  No Two Doctors Have the Same Name

```ruby
class Doctor < ActiveRecord::Base
  # unique last name
  validates :last_name, uniqueness: true

  # unique first name / last name pair
  # "two instances with the same last_name cannot also have the same first_name"
  validates :first_name, uniqueness: { scope: :last_name }

  # length of last name must be at least 3
  validates :last_name, length: { minimum: 3 }
end
```