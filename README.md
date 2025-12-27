# E-commerce-Domain-Projects
collaborative,content-based filtering,session-based recommendations,A/B testing framework.
class HybridRecommender:
 def __init__(self):
  self.collabaorative_model=collaborativefiltering()
  self.content_model=contentbasedfiltering()
  self.popularity_model=popularitybased()
def recommend(self,user_id,product_id,n=10):
 collab_recs = self.collaborative_model.recommend(user_id,n*4)
 content_recs=self.content_model.recommend(product_id,n*3)
 pop_recs = self.popularity_model.recommend(n*3)
 final_recs = rank_fusion([collab_recs,content_recs,pop_recs],
                          weights=[0.4,0.3,0.3])
 return final_recs[:n]
