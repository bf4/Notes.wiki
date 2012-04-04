Some unorgnized scratch notes

When Ruby says: 

    You have already activated rake 0.9.2, but your Gemfile requires rake 0.8.7. Using bundle exec may solve this.
then you need to put 

    gem 'rake', '=0.8.7' 
before any "require rake" in your app

Mock an object's instance methods and set them arbitrarily

     require 'ostruct'
     class MethodsMock
       # from http://www.fngtps.com/2007/using-openstruct-as-mock-for-activerecord/
       OpenStruct.__send__(:define_method, :id) { @table[:id] }
    
       # optionally specify a parent
       def self.from_class(klass,parent_klass=nil)
         if parent_klass
           meths = []
           (klass.ancestors - parent_klass.ancestors[1..-1]).each do |a|
             meths.concat(a.instance_methods(false))
           end
         else
           meths = klass.instance_methods(false)
         end
         methods_to_open_struct(meths)
       end
    
       private
    
       def self.build_methods_hash(meths)
         hash = {}
         meths.each {|m| hash[m.to_sym] = nil }
         hash
       end
    
       def self.methods_to_open_struct(meths)
         OpenStruct.new(build_methods_hash(meths))
       end
    
     end


# command line stuff


see all the partials render in rails production logs sorted and with number of views (could be better)


     cat log/production.log*  | grep Render | ruby -pe 'STDIN.readlines.map {|l| l.split(/ /).select {|i| i =~ /\// && !(i =~ /reqs\/sec/ || i =~ /\[/ || i =~ /gems/) }.map {|i| puts i.strip}  }' | sort |  uniq -c | ruby -pe 'STDIN.readlines.sort_by {|i| i[/\b\d+\b/].to_i}.each {|i| puts i.strip}' |  tee rendered_partials.log

git reset for bash_profile

    alias gitreset="git reset --hard origin/$(git branch | grep '*' | cut -d' ' -f2)"


# C# and .NET (MVC) Stuff

## Mac
* http://www.mono-project.com/Mono:OSX

## Blog / Articles
* http://weblogs.asp.net/scottgu/
* http://stephenwalther.com/blog/

## Tutorials
* http://www.codeproject.com/Articles/207797/Learn-MVC-Model-view-controller-Step-by-Step-in-7
* http://www.asp.net/get-started
* http://www.csharp-station.com/Tutorial.aspx
* http://msdn.microsoft.com/en-us/vstudio/hh341490

## REPL code
* http://rickardnilsson.net/post/2012/01/01/csharp-repl-and-interactive-interpreter.aspx
* https://bitbucket.org/rickardn/csrepl/wiki/Home
* http://www.mono-project.com/CsharpRepl
* http://www.sliver.com/dotnet/SnippetCompiler/

## Info
* http://msdn.microsoft.com/en-us/vstudio/hh388566
* http://msdn.microsoft.com/en-us/default.aspx
* http://msmvps.com/blogs/coad/archive/2005/05/20/c-resources.aspx

## Books
* free ebook: http://www.programmersheaven.com/2/CSharpBook
* http://csharpindepth.com/Downloads.aspx
* http://www.albahari.com/nutshell/

## Misc
* http://www.linqpad.net/
* http://www.innerworkings.com/
* http://events.microsoft.com/Pages/Home.aspx#m=%3Br%3D0%3Bs%3D%3Byourrole%3D2%3Beventtype%3D2%3Blevel%3D2%3Btimelength%3D2%3Bv%3Dlist%3Bpi%3D%3Bmi%3D%3Bsi%3D%3Bai%3D