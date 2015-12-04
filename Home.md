Hampus Jarleborn - HJ222HI

# Rapport

## Säkerhetsproblem

  ## SQL Injections

  ##### Beskrivning

  SQL injections är när använadren skickar in egna SQL sataser för att komma åt eller förstöra information på sida. Det krävs dock att sidan använder en databas, för annars finns det inget att skicka förfrågningar till.[1]

  ##### Följder

  Som det står i texten över så kan en användare om SQL injections är möjliga komma åt saker som lösenord och annan känslig data, och änvända dessa på de sett dom finner bäst. Och det är sällan eller aldrig bra.


  #### I Labby Mezzage

  I Labby Mezzage finns det möjligheter för att göra SQL injections, tillexempel kan man logga in som senaste inloggade användaren genom att skriva in vilken mail adress som helst som email och sendan skriva 1'or'1'='1 som då gör att det alltid blir true.

  ##### Förslag på lösning

  Lösningen skulle jag säga är att istaället för att skriva SQL sataserna som dom är gjorde i Labby Mezzage så bör man parametrisera dom istället för att konkatinera dom.
  Man kan också skyddda sig mot detta genom att använda storedprocedures och på så viss inte vissa SQL satsen.[1]




  ## XSS (Cross site scripting)

  ##### Beskrivning

Cross site scripting eller XSS är när en använadere lyckas stoppa in kod som hen själv har skrivit i din sida. Detta sker allt som oftast genom inputs. Och så kan hen föra in kod som kan ändrar vad sidan kan göra eller hur den ser ut.


  ##### Följder

  XXS kan vara farligt då det gör så "hacker"-användaen kan stjäla information i form av kännslig data om antignen andra användaren eller själva utvecklaren. "hacker"-användaen kan också ändra vad sidan gör så att den blir orbuk bar och på så sätt inte används och då tjänar ju inte utvecklaren några pengar.[2]

  ##### Förebyggande åtgärder

Det viktiga är att man validerar man ska alltid se till så att man säkrar att det som kommer in till sidan är det man vill att det ska vara och inget annat. Framförallt ska man se till så att man inte kan stoppa in taggar, varken script eller HTML. Man kan också göra en så kallad white-list validation där man kräver vissa tecken och eller längder på det användaren matar in.
  ### I Labby Mezzage

I Labby Mezzage kan man inte mata in script taggar, men däremot så kan mman mata in HTML och CSS. Detta gör att man kan påverka sidans utsende. Detta kanske låter harmlöst men man kan till exempel dölja fältet där man matar in meddelandet och sedan göra ett eget, som inte bara skickar ett meddelnade till sidans server utan som också skickar vidare användarens sessionID och uppgifter. Det ända man hade behövt göra är att skriva detta i meddelande rutan

    <form action="hacksite.com/HackTheTHing.php">
      E-post:<br>
      <input type="text" name="epost" value="exampel@ex.com">
      <br>
      Message:<br>
      <input type="text" name="message" value="">
      <br><br>
      <input type="submit" value="Submit">
    </form>


  ##### Förslag på lösning

  Som jag skrev ovan så borde man valdiera bättre och på så viss inte låta taggar hamna på sidan. 

  ## Session Hijacking

  ##### Beskrivning

  ##### Orsak

  ##### Förebyggande åtgärder

  ### I Labby Mezzage

  ##### Problem

  ##### Förslag på lösning

## Prestandaproblem

## Mina Egna övergripande reflektioner

[1] OWASP foundation, "Top 10 2013-A1-Injection", 23 Juni 2013 [Online] Tillgänglig: https://www.owasp.org/index.php/Top_10_2013-A1-Injection [Hämtad: 1 december, 2015].

[2] OWASP foundation, "Top 10 2013-A3-Cross-Site Scripting", 23 Juni 2013 [Online] Tillgänglig: https://www.owasp.org/index.php/Top_10_2013-A3-Cross-Site_Scripting_(XSS) [Hämtad: 1 december, 2015].
<!--
Rapporten ska vara tydligt uppmärkt med ditt namn (och LNU-användarnamn).

Rapporten ska vara tydligt uppdelad i tre delar

Säkerhetsproblem

Prestandaproblem (främst front-end - vi fokuserar inte på kodoptimeringar i back-end)

Egna övergripande reflektioner

Varje säkerhetsproblem/prestandaproblem du hittar med applikationen ska tydligt
redovisas enligt följande

Bra och tydlig rubrik på problemet

Vad problemet innebär, teori om problemet (referens till teori fodras)

Vilka eventuella följder problemet kan skapa (gäller främst säkerhetshål)

Hur man åtgärdar problemet (referens till teori fodras) -->

