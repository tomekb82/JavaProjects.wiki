http://andrzejklusiewicz.blogspot.com/2010/11/kurs-oracle-plsql.html

przykładowa procedura - zamiana varchar na tablice wartosci po ktorych mozemy iterowac:

set serveroutput on;

declare
      l_input varchar(4000) := '10,21,33';
      l_count binary_integer;
      l_array dbms_utility.lname_array;
    begin
      dbms_utility.comma_to_table
      ( list   => regexp_replace(l_input,'(^|,)','\1x')
      , tablen => l_count
      , tab    => l_array
     );
     dbms_output.put_line(l_count);
     for i in 1 .. l_count
     loop
       dbms_output.put_line
       ( 'Element ' || to_char(i) ||
         ' of array contains: ' ||
         substr(l_array(i),2)
         
       );
      if(substr(l_array(i),2) = 2222) then
            dbms_output.put_line('OK');
         end if;
     end loop;
  end;