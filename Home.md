Welcome to the rohilla_algorithm wiki

Problem : A city like Mumbai has over 100 localities (Sakinaka, Colaba , Kandivali West etc.). Depending on the demand and supply, every locality would require variable human resource. Given that the total resource available is limited, the target is to distribute the human resource among the given localities. 

We assign a weight wi to eac locality such that sum(wi) = 1 . Then multiply wi with total no. of data collectors ,i.e., 40 such that sum(w'i) = 40. The target is to now create clusters of localities so that the sum of data collectors assigned to the cluster is as close to integer as possible. The constraint is that localities should be touching each other.