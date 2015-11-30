Create and migrate production database:
`RAILS_ENV=production rake db:create db:migrate`

Mark server to restart: `touch tmp/restart.txt`

Remove updated_at column from Measurements table: 
`rails generate migration RemoveUpdatedAtFromMeasurements updated_at:datetime`