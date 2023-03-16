
## De analysefase staat in gezamenlijk wiki:  [Link analyse wiki](https://github.com/Tolga1999/look-and-feel-living-styleguide/wiki/Analyseren)



## De bouwfase: 
Na het bouwen heb ik een pull requests verstuurd met behulp van Tolga, om mijn branche te merge naar de main.
[Link merge](https://github.com/Tolga1999/look-and-feel-living-styleguide/pull/39)

HTML CODE: 

```

    <!-- Content forms -->
    <section id="formulieren">
      <h2>Formulier</h2>

  <h3>Tekst input</h3>
  <p>Een tekstinvoer is een veld waarin gebruikers tekst kunnen invoeren</p>
  <br>
  <h4>Anatomie</h4>
  <p>Tekstinvoer kan gebruikersinvoer op twee verschillende manieren weergeven:</p>
  <br>
  <li><b><em>Tekstinvoer met een enkele regel tekst</em></b></li>

  <div class="container-anatomy-1">
    <img class="img-anatomy" src="assets/forms/anatomy-1.svg"/>
    <ol>
      <li>Container</li>
      <li>Label</li>
      <li>Placeholder / Input text (optional)</li>
    </ol>
  </div>

  <li><b><em>Tekstgebied met meerdere regels tekst in een tekstinvoer met vaste hoogte</em></b></li>
  <div class="container-anatomy-2">
    <img class="img-anatomy" src="assets/forms/anatomy-2.png" />
    <ol>
      <li>Container</li>
      <li>Label</li>
      <li>Placeholder</li>
      <li>Counter</li>
    </ol>
  </div>

  <h4>Gebruik</h4>
  <p>Vertel hoe dingen toegepast moeten worden.</p>
  <ul class="container-wrapper">
    <li><img class="img-wrapper" src="assets/forms/label.svg"/>
      <p><b>Label</b></p>
      <p>Vermijd het maskeren van het label: houd het label altijd zichtbaar).</p>
    </li>
    <li> <img class="img-wrapper" src="assets/forms/width.svg"/>
      <p><b>Breedte & Nabijheid</b></p>
      <p>Gebruik visuele nabijheid.</p>
    </li>
    <li> <img class="img-wrapper" src="assets/forms/auto-focus.svg"/>
      <p><b>Auto-focus</b></p>
      <p>Automatische scherpstelling instellen.</p>
    </li>
    <li> <img class="img-wrapper" src="assets/forms/layout.svg"/>
      <p><b>Layout</b></p>
      <p>Plaats tekstinvoer op dezelfde regel als de totale breedte past in de schermbreedte en als de invoer
        gekoppeld is.
        Gebruik breedte als afbetaling (zoals postcode voorbeeld</p>
    </li>
  </ul>

    <h4>HTML Code</h4>
      <pre class="form-example-code-html">
        <code>
          &lt;form method="POST" class="form-code">&lt;/form&gt;
           &lt;p&gt;&lt;label&gt;Naam:
            &lt;input name="name" required autocomplete="send name"&gt;&lt;/label&gt;&lt;/p&gt;
             &lt;p&gt;&lt;label&gt;Achternaam:
            &lt;input name="family-name" required autocomplete="send family-name"&gt;&lt;/label&gt;&lt;/p&gt;
             &lt;p&gt;&lt;label&gt;Telefoonnummer:
            &lt;input type=tel name="tel" autocomplete="send tel"&gt;&lt;/p&gt;
             &lt;p&gt;&lt;label&gt;E-mail:
            &lt;input type="email" required autocomplete="send email">&lt;/label&gt;&lt;/p&gt;
             &lt;p&gt;&lt;label&gt;Schrijf je E-mail
            &lt;textarea name="text" rows="4" minlength=18 maxlength=200>Hoi, buurtgenoot!
            &lt;/textarea&gt;&lt;/label&gt;&lt;/p&gt;
              &lt;title&gt;Verstuur email</title>
             &lt;p class="form-box"&gt;&lt;button class="form-button"type="submit">Verstuur E-mail
             &lt;/button&gt;&lt;/p&gt;
         &lt;/form&gt;
        </code>
      </pre>
  
      <h4>CSS code</h4>
      <pre class="form-example-code-css">
      <code>
        .form-code {
          background-color: #D6D6E1;
          width: 60%;
          height: 32rem;
          padding: 1rem;
          border-radius: 5px;
        }
       
        .form-code input,
         textarea {
          width: 100%;
          padding: 10px 10px;
          margin: 8px 0;
          box-sizing: border-box;
          border: 1px solid  #333467;
          border-radius: 5px;
          resize: none;
        }
       
        input, label, textarea {
          display:block;
        }
       
        .form-code input:focus-visible {
            outline: 2px solid #333467;
            border-radius: 3px;
        }
       
        .form-code textarea:focus-visible {
          outline: 2px solid #333467;
          border-radius: 3px;
        }
       
         .form-button {
            background-color: #333467;
            border: none;
            color: white;
            padding: 16px 32px;
            text-decoration: none;
            border-radius: 5px;;
            cursor: pointer;
          }
       
          .form-box {
            text-align: center;
            font-family: arial;
            color: #515183;
          }
      </code>
    </pre>
    </div>
    <h4>Visuele HTML & CSS code</h4>
    <form method="POST" class="form-code">
      <p>
        <label>Naam:
          <input name="name" required autocomplete="send name">
        </label>
      </p>
      <p>
        <label>Achternaam:
          <input name="family-name" required autocomplete="send family-name">
        </label>
      </p>
      <p>
        <label>Telefoonnummer:
          <input type=tel name="tel" autocomplete="send tel">
        </label>
      </p>
      <p>
        <label>E-mail:
          <input name="email" required autocomplete="send email">
        </label>
      </p>
      <p>
        <label>Schrijf je E-mail
          <textarea name="text" rows="4" minlength=18 maxlength=200>Hoi, buurtgenoot!</textarea>
        </label>
      </p>
    
      <p class="form-box">
        <title>Verstuur email</title>
        <button class="form-button" type="submit">Verstuur E-mail</button>
      </p>
    </form>
    </section>
```

CSS: 

```
/* FORM: Hier wordt het Gebruik van de forms weergegeven */
 
.container-wrapper {
 display: flex;
 flex-wrap: wrap;
 list-style: none;
 margin-top: 1rem;
 gap: 2rem 0;
 margin-bottom: 2rem;
}
 
.container-wrapper li  {
 padding: 0 20px 0 10px
}
 
.img-wrapper  {
 background-color: #D6D6E1;
 width: 350px;
 height: 300px;
 padding: 1rem;
 border-radius: 5px;
 }
 
.container-wrapper p {
 max-width: 350px;
}
 
/* FORM: hier wordt displaying HTML & CSS weergegeven */
.form-example-code-html,
.form-example-code-css {
 background-color: #D6D6E1;
 width: 100%;
 height: 32remx;
 border-radius: 5px;
 margin-top: 1rem;
 margin-bottom: 1rem;
}
 
/* FORM: hier playing HTML & CSS weergegeven */
.form-code {
 background-color: #D6D6E1;
 width: 60%;
 height: 32rem;
 padding: 1rem;
 border-radius: 5px;
}
 
.form-code input,
textarea {
 width: 100%;
 padding: 10px 10px;
 margin: 8px 0;
 box-sizing: border-box;
 border: 1px solid  #333467;
 border-radius: 5px;
 resize: none;
}
 
input, label, textarea {
 display:block;
}
 
.form-code input:focus-visible {
   outline: 2px solid #333467;
   border-radius: 3px;
}
 
.form-code textarea:focus-visible {
 outline: 2px solid #333467;
 border-radius: 3px;
}
 
.form-button {
   background-color: #333467;
   border: none;
   color: white;
   padding: 16px 32px;
   text-decoration: none;
   border-radius: 5px;;
   cursor: pointer;
 }
 
 .form-box {
   text-align: center;
   font-family: arial;
   color: #515183;
 }

```

## Feedback kampvuur sessie 
