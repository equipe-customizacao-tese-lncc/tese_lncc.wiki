% CONFIGURAÇÕES DE USUÁRIO
% ---
% ---
% Theorems with box

\usepackage{mdframed}
\newmdtheoremenv{boxRemark}{Remark}

\let\oldremark\remark
\let\oldendremark\endremark
\renewenvironment{remark}
  {\begin{mdframed}[nobreak=true]\boxRemark}
  {\endboxRemark \end{mdframed}}	
% ---