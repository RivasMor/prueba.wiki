# import componente: 
import Componente from './Componente';

# LLamar a un componente: 
`<Componente/>`
# isLargeScreen:
import { useMediaQuery, useTheme } from "@mui/material";

const theme = useTheme();

const isLargeScreen = useMediaQuery(theme.breakpoints.up("lg"));

maxWidth: isLargeScreen ? 300 : "100%";

# CARD Generic

`<Card
        sx={{
          maxWidth: isLargeScreen ? 300 : "100%",
          height: "30vh",
          maxHeight: "80vh",
          boxShadow: "0px 8px 20px rgba(0, 0, 0, 0.9)",
          border: "3px solid rgba(255,255,255,0.2)",
          backdropFilterfilter: "blur(20px)",
        }}
      >
        <CardContent sx={{ bgcolor: "lightblue" }}>
          <Typography
            gutterBottom
            variant="h6"
            sx={{
              height: 15,
              opacity: 10,
              display: "flex",
              justifyContent: "center",
            }}
          >
            Titulo
          </Typography>
        </CardContent>
        <CardContent>
          <Typography component="div">Busqueda</Typography>
          <Typography component="div">Busuqeda</Typography>
        </CardContent>
      </Card>`

# Array MAP
`{pacientes.map((paciente) => (
            <Typography>
              {paciente.title}
            </Typography>
          ))}`

# OnClick

`onClick={(e) => {
                      setLabelVisible(true);
                      handleFilterChange(e);
                    }}`