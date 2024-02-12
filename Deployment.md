## Vercel

Doordat ik nu ga werken met EJS, kan ik niet meer simpel Github pages gebruiken voor deployment. Ik had begin van eerste week met de EJS workshop aan docent gevraagd hoe dat dan kan. Hij liet iets zien laatst maar ik wist niet meer. 

Dus ik dacht, ik ga even Googlen en kwam op: [Kanakkkholwal](https://kanakkholwal.medium.com/how-to-deploy-your-node-js-backend-on-vercel-a-step-by-step-guide-21796db74601)

Dus ik heb een vercel.json toegevoegd
```json
{
    "version": 2,
    "builds": [
      {
        "src": "server.js",
        "use": "@now/node"
      }
    ],
    "routes": [
      {
        "src": "/(.*)",
        "dest": "server.js"
      }
    ]
  }

```

Ook zag ik [Vercel Guid using express](https://vercel.com/guides/using-express-with-vercel)

Hier heb je aan einde van server.js een module.export = app. Ik had dat gekopieerd en geplakt en dan gedeployt via Vercel. Dan wanneer je naar de site gaat kreeg je wit scherm met een Node error dus hij deed wel iets met Node. 

Toen had ik app verandert naar express want ik had helemaal geen app variable en nu krijg ik deze error: 
![Vercel error](https://github.com/xiaonanpols21/WAFS-2.0/blob/main/public/wiki-img/deployment-error.png)

Als je kan zien met volgende screen shot, heb ik veel geprobeerd om dit zelf op te lossen.
![Vercel commits](https://github.com/xiaonanpols21/WAFS-2.0/blob/main/public/wiki-img/vercel-commits.png)

## Render

Ik kreeg als tip van een klasgenoot om te deployen op Render. Hij liet mij zien dat hij ook op Render deployt dus ik ben dat gaan gebruiken. Deployen was simpelweg de form in vullen, dus nu is mijn site live op render: [Xiao Foods](https://xiao-foods.onrender.com/)

