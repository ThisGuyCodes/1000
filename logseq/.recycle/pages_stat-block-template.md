template:: stat-block

	- ``{
	  var extList = function(prop) {
	    prop = (prop || "").trim();
	    list = prop.split(",");
	    list = list.map(v => v.trim().toLowerCase());
	    list = list.filter(v => v);
	    return list.sort();
	  };
	  
	  var p = c.page.props;
	  var cr = parseInt(p.cr);
	  var prof = Math.max(Math.ceil(cr / 4)+1, 2);
	  var die = parseInt(p.die);
	  var healthmod = parseInt(p.healthmod) || 0;
	  var armormod = parseInt(p.armormod) || 0;
	  var speed = parseInt(p.speed);
	  var abprof = extList(p.abprof);
	  var skprof = extList(p.skprof);
	  var skexp = extList(p.skexp);
	  
	  skexp.filter(sk => !skprof.includes(sk)).forEach(sk => skprof.push(sk));
	  skprof.sort();
	  
	  var aborder = ["str", "dex", "con", "int", "wis", "cha"];
	  var ab = {
	    str: p.str,
	    dex: p.dex,
	    con: p.con,
	    int: p.int,
	    wis: p.wis,
	    cha: p.cha,
	  };
	  for (const [ability, value] of Object.entries(ab)) {
	    ab[ability] = parseInt(value);
	  };
	  
	  mod = {};
	  for (const [ability, value] of Object.entries(ab)) {
	    mod[ability] = Math.floor((value - 10) / 2);
	  };
	  
	  var d = function(count, sides) {
	    const avg = (sides / 2) + 0.5;
	    return Math.ceil(count * avg);
	  };
	  
	  var renVal = function(v) {
	    if (v < 0) {
	      return "-"+v;
	    } else {
	      return "+"+v;
	    };
	  };
	  
	  var abProf = function(ab) {
	    if (abprof.includes(ab)) {
	      return "^{x}";
	    } else {
	      return "";
	    };
	  };
	  var skProf = function(ab) {
	    if (skprof.includes(ab)) {
	      return "^{x}";
	    } else {
	      return "";
	    };
	  };
	  var skExp = function(ab) {
	    if (skexp.includes(ab)) {
	      return "^{x}";
	    } else {
	      return "";
	    };
	  };
	  
	  
	  var title = function(s) {
	    return s.charAt(0).toUpperCase() + s.substring(1).toLowerCase();
	  };
	  }``
	- CR: ``cr``
	- AC: ``8 + mod.dex + armormod``
	- Hit Points: ``d(cr, die) + mod.con * cr + healthmod`` (``cr``d``die`` + ``mod.con * cr + healthmod``)
	- Speed: ``speed``ft
	- Proficiency Bonus: ``renVal(prof)``
	- |``aborder.map(ab => ab.toUpperCase()).join("|")``|
	  |``aborder.map(a => ab[a]+"("+renVal(mod[a])+")"+abProf(a)).join("|")``|
	- Skills: ``skprof.map(sk => skExp(sk) + title(sk)).join(", ")``
-