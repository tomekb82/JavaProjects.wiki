
zmiana klas CSS dla obiektow o id zaczynajacym się do 'rozw_' oraz 'zwin_':

    function expandAll(){
      $("[id^='rozw_']").attr("class","hiddenContent");
      $("[id^='zwin_']").attr("class","visibleContent");
    }

operacje bezposrednio na id="test"
    $("#test").attr("class","hiddenContent");
