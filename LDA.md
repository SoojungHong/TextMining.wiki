LDA is a generative probabilistic model of a corpus. 
The basic idea is that documents are represented as random mixtures over latent topics
Each topic is characterized by a distribution over words.

LDA generative process for each document w in a corpus D: 

      1. Choose N ∼ Poisson(ξ)

      2. Choose θ ∼ Dir(α) 
    
      3. For each of the N words wn:

           (a) Choose a topic zn ∼ Multinomial(θ). 

           (b) Choose a word wn from p(wn |zn,β), a multinomial probability conditioned on the topic zn.

