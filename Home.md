_Welcome to the Benzerdjeb-pandoc wiki!_

##  Pour écrire le rapport médical: 
modifier rapport-type.md en respectant la syntaxe markdown, l'enregistrer sous le nom spécifique, disons MonPatient.md

2. lancer à l'aide du terminal la commande `pandoc -S -s --latex-engine=xelatex --template=template-medical.tex MonPatient.md -o MonPatient.pdf` 

3. et voilà!  

4. pour les coros remplacer template-medical.tex par template-coro.tex.  

**À vous de jouer maintenant!**