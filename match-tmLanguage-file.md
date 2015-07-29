```
{{set x='1'}}
{{set data=[1, 2]}}
{{ x ~}}  end
{{#each(data)   ~}}
{{this}}
{{~/each}}

{{ x + y}}
{{ x + "1"}}
{{ y - 1 }}

{{! zhu shi }}

{{!  {{ aa === true }}  }}

{{%

{{x}}

%}}

{{ aa === true }}

{{#if(aaa === true)}}
    //code
{{/if}}

{{ set (a = 1, b = 2) }}
{{include ("sub.xtpl") }}
in parent:
a = {{ a }}
b = {{ b }}

{{#each(arr)}}
{{root.name}} {{name}}
{{/each}}

{{#each(x.slice(1))}} {{this}} {{/each}} // => 2 3

{{#if( x>1 && y<2)}}
{{/if}}

{{#if(!x)}}
{{/if}}

<div id="J_name" class="{{#if(aaa===1)}}classname{{/if}}">
    
</div>

<div class='{{#if(aaa===1)}}classname{{/if}}'>
    
</div>

<div class="name aaa === aa">
    
</div>

<script>
function(aaa, bbb){
    if (aa === true) {}
}
</script>
```