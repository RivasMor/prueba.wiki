# import componente: 
import Componente from './Componente';

# LLamar a un componente: 
`<Componente/>`
# isLargeScreen:
import { useMediaQuery, useTheme } from "@mui/material";

`const theme = useTheme();

const isLargeScreen = useMediaQuery(theme.breakpoints.up("lg"));`

maxWidth: isLargeScreen ? 300 : "100%";
