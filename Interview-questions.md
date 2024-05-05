## HTML

#### 1. Mi a különbség az inline és a block element között? Sorolj fel néhány html taget, ami block és ami inline típusú példaként?
#### 2. Sorolj fel pár szemantikus HTML taget! 
#### 3. Milyen HTML lista típusokat ismersz? 
#### 4. Ha egy oldalon navigációt szeretnél készíteni, akkor ahhoz milyen HTML elemeket használnál?
#### 5. Mi az SVG HTML-ben? Mit tudsz az SVG spriteról? Hogyan tudunk egy SVG elemet a spriteból megjeleníteni?

## GIT

#### 1. Használtál-e már GIT verzió kezelőt?
#### 2. Mi az a GIT repository? 
#### 3. Milyen alapvető GIT parancsokat ismersz?
#### 4. Mi a különbség a `git fetch` és a `git pull` parancs között?

#### 5. Mit teszel, ha a lokális repoban commitolsz, de a távoli repóban is közben érkeznek commitok és felszeretnéd küldeni a távoli repóba a változtatásokat?
#### 6. Mi a különbség a `merge` és a `rebase` között?
#### 7. Leágaztál lokálisan, viszont a távoli master branchen változott több fájl, de te csak 1 bizonyos fájlban történt változásokat szeretnéd a lokális branchedre átvezetni, hogy lehet ezt megtenni? 
```
git fetch
git checkout <origin/branch-neve> <file-utvonal>
```

#### 8. Hogyan tudsz átemelni egy commitban történt változásokat a saját brancedre?
#### 9. Mi az a squassolás?

## CSS/SCSS

#### 1. Hogyan érünk egy HTML elemet, ami id -val rendelkezik?
#### 2. Mit tudsz a flexboxról?
#### 3. Hogyan rendezel egy flex elemet verikálisan/horizontálisan középre?
#### 4. Alapértelmezetten a flex elemek több sorba törnek? Ha nem, akkor mi az a parancs, amivel több sorba törnek?
#### 5. Van egy csengő ikonod, amihez szeretnél egy badge -t megjeleníteni a jobb felső indexbe. Position paranccsal ezt, hogy tennéd meg?


## JS/TS

#### 1. Mi a különbség a `var`, `let` és a `const` között?
#### 2. Milyen ES6 -os feature-öket ismersz? Melyik mire való?
pl.: let/const, arrow fv., spread op., rest op. (fv. paraméterkehez), template literalok, modules (import/export), async/await
#### 3. Mi az Object/Array destructing?
```js
const { a, b } = { a: 'alma', b: 'körte' };
```
#### 4. Hogyan állapítanád meg, hogy egy JS objektum üres-e? 
 - Object.keys
 - for..in
 - JSON.stringify
#### 5. Van egy JS tömböd, amibe objektumok vannak, hogyan keresnéd meg benne azt az objektumot, amelyiknek az adott propertyjének adott értéke van? 
pl. `const arr = [{id: 1, name: 'alma'}, {id: 2, name: 'körte'}];` Keressük azt az objektumot, ami tartalmazza a 'körte' értéket?
#### 6. Mi az a promise? 
#### 8. Hogyan működik az async/await? Mi használható alternatívaként helyette?
#### 7. Hogyan tudunk konkurens módon promisokat futtatni, hogy ne várjon az egyik a másikra?

***
#### 0. Ha typescript hiba keletkezik arról mikor értesülünk? Futási vagy fordítási időben?
#### 1. Mi az a két módszer, amivel típusokat definiálhatunk typescriptben?
#### 2. Mi a különbség a type alias és az interface között? 
 - az interfészekkel egy objektum felépítését tudjuk leírni
 - az interfészeket extendálhatjuk csupán azzal, hogy újradeklaráljuk
 - az interfészek esetén gyorsabb a type check (name cache miatt)
 - type aliassal tudunk primítiv tipusokat definiálni

#### 3. Mi az a Union type?
```ts
type Size = 'small' | 'medium' | 'large'
```

#### 3. Hogyan mergelünk két objektumot leíró típust? 
```ts
type Location = { x: number } & { y: number }
```

#### 4. Mondj pár beépített utility type -ot.
`Record, Readonly, Pick, Omit stb.`

#### 5. Mi az a tuple?
```ts
type Data = [string, number, boolean]
```

#### 6. Mire való a readonly megkötés ts ben? 

#### 7. Mik azok a generikusok?


## VUE/NUXT

1. 
 