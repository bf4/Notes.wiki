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