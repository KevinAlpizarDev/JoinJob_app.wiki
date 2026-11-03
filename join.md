rails g authentication 

 rails db:migrate

rails g migration add_role_to_user role:integer
 rails db:migrate


borro password de rails routes 

agrego   resources :posts, only: [:index, :show]


  # allow_unauthenticated_access only: %i[ new create ]