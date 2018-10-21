## lancer les tests
connection a postgres en admin (le default auser est postgres)

psql -U postgres

ALTER USER mtg_admin CREATEDB;

\q

editer le fichier database.yml

puis 

rails generate rspec:install

rake db:test:prepare

rspec spec/