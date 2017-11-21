# Votações
   Os dados de votações dos parlamentares são geradas à partir das proposições (que são atos legislativos). Uma Proposição é identificada univocamente pelos atributos:
* siglaTipo
* numero
* ano 
Alguns exemplos PEC171/93, PL4.302/98

# Importando as votações

> scrapy runspider spider_voteevents.py -a tipo='PEC' -a numero='171'   -a ano='1993' -o PEC17193.json
  
