
## Add a new database field


1. 

    #app/db/schema.rb
    #Add the field.

2. 

    #app/db/seeds.rb or /seed_xxx.json
    #The new field must be initialized with data in seeds or seeding will fail for that table.

3.

    #app/models/
    #Add validates_presence_of to appropriate file if required.

4.

    #app/controllers/
    #Add to params.require(...) in appropriate file.

5.

    #app/views/xxx
    #Add to the line: json.(xxx, :id, :name, ...)
    #in xxx.json.jbuilder

6.

    #Generate migration file.
    cd ~/Desktop/fysio2
    bin/rails generate migration yyy

7.

    Add changes to the file created in db/migrate. For example:

    def change
        add_column :categories, :description, :string
        add_column :categories, :infolink, :string
        Category.find_each do |ca|
          ca.description = "test"
          ca.infolink = "http://localhost"
          ca.save!
        end
      end

8.

    You may need to add initializations to app/helpers/publication_creator.rb
    Find a comparable field in the table you are adding a field to and add all the analogous statements.

9.

    #migrate
    bin/rails db:migrate RAILS_ENV=development

    #For a complete db reset: (you may need to close any connections to the database)
    rake db:purge
    rake db:migrate
    rake db:seed
    #or
    rake db:reset

10.

    #rollback migrations
    rails db:rollback


