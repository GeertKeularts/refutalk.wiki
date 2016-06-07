DEVISE users#create
DEVISE users#new
DEVISE users#destroy
​
devise_for :users
​
dutchies#index  | dutchies GET  |  /dutchies
dutchies#show   | dutchie GET  | /dutchies/:id
​
requests#create | dutchie_requests POST | /dutchies/:dutchie_id/requests
requests#new    | new_dutchie_request GET | /dutchies/:dutchie_id/requests/new
​
resources :dutchies, only: [:index, :show] do
  resources :requests, only: [:new, :create]
end
​
​
profiles#show   | profile* GET  | /profile
profiles#edit   | profile* EDIT | /profile
profiles#update | profile* PATCH| /profile
​
resource :profile, only: [:show, :edit, :update]
​
dutchies/requests#index   | dutchierequests* GET | /dutchies/requests
dutchies/requests#accept  | dutchierequests* PATCH | /dutchies/requests/:id
​
namespace :dutchies do
  resources :requests, only: [:index] do
    member do
      patch :accept
      patch :refuse
    end
  end
end
​
​
refugees/requests#index   | refugeerequests* GET | /refugees/requests
​
namespace :refugees do
  resources :requests, only: [:index]
end
*Takes the current user_id