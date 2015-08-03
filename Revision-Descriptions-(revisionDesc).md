##Moving forward

While editing texts, please ensure that any changes you make are documented in the `<revisionDesc>`, whether manually or with scripts.

An EpiDoc compliant `<revisionDesc>` would look something like this: 

1. `<revisionDesc>
      <change when="YYYY-MM-DD" who="Jo Schmo">edited markup</change>
   </revisionDesc>`

##Past problems

In the past, the `<revisionDesc>` of texts often looked more like this:

2. `<revisionDesc>
    <change>
      <date>YYYY</date>
      <respStmt>
          <name>Jo Schmo</name>
          <resp>tagging</resp>
       </respStmt>
       <item/>
    </change>
</revisionDesc>`

...some of these have been commented out using `<!--...-->` during an interim stage of EpiDoc conversion.

Legacy `<revisionDesc>` elements can be converted to EpiDoc compliance in this way:

3. `<revisionDesc>
    <change>
      <date>YYYY</date>
          <name>Jo Schmo</name>
            tagging
    </change>
</revisionDesc>`

In other words, by getting rid of `<respStmt>`, `<resp>`, and `<item>`.

Alternatively, by transforming -- either with a script or manually -- format #2 into format #1. 

No script has yet been written for this, or for un-commenting the `<revisionDesc>` elements that have been commented out in the past. 
